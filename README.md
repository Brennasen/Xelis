#!/bin/bash

# =============================================================
# 0. ERROR TRACKING ENGINE (Non-Verbose)
# =============================================================
set -e          # Exit on command failure
set -u          # Error on unset variables
set -o pipefail # Capture errors in piped commands

# Section tracking for precise refactoring
CURRENT_SECTION="Initialization"

# Capture the last command and its section
trap 'last_command=$current_command; current_command=$BASH_COMMAND' DEBUG

error_handler() {
    local line=$1
    local code=$2
    local cmd=$last_command
    
    echo ""
    echo "------------------------------------------------------------"
    echo "!!! CRITICAL FAILURE DETECTED !!!"
    echo "SECTION: $CURRENT_SECTION"
    echo "LINE:    $line"
    echo "CODE:    $code"
    echo "CMD:     $cmd"
    echo "------------------------------------------------------------"

    auto_recover "$code" "$line" "$CURRENT_SECTION"
}

trap 'error_handler $LINENO $?' ERR

auto_recover() {
    local code=$1
    local line=$2
    local section=$3
    local retry_file="/tmp/worker_retry_count"
    
    [ -f "$retry_file" ] || echo "0" > "$retry_file"
    local count=$(cat "$retry_file")

    echo ">> [System] Recovery attempt $((count+1))/3 for section: $section"

    # Recovery Strategy: Process Cleanup
    if [[ "$code" == "127" || "$code" == "1" ]]; then
        pkill -9 SRBMiner-MULTI || true
        sleep 2
    fi

    # Recovery Strategy: Permission/Sudo issues in Optimizations
    if [[ "$section" == *"ADAPTABLE OPTIMIZER"* ]]; then
        echo ">> [Fix] Optimization failure. Disabling flags and continuing..."
        OPT_FLAGS+=" --disable-huge-pages --disable-msr-tweaks"
        echo "0" > "$retry_file" # Reset count to allow bypass
        return 0
    fi

    if [ "$count" -ge 2 ]; then
        msg="❌ PERMANENT FAILURE: [$MY_WORKER]
Section: $section
Line: $line
Code: $code
Manual intervention required."
        
        curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_API_KEY/sendMessage" \
             -d chat_id="$TELEGRAM_CHAT_ID" -d text="$msg" > /dev/null || true
        
        echo ">> PROCESS PAUSED. Fix the section [$section] and restart."
        echo "0" > "$retry_file"
        read -p "Press [Enter] to exit..." 
        exit $code
    else
        echo $((count+1)) > "$retry_file"
        sleep 5
        return 0
    fi
}

# =============================================================
# 1. CREDENTIALS & CONFIG
# =============================================================
CURRENT_SECTION="1. CREDENTIALS & CONFIG"
WALLET="xel:lm2rw5nq2k8wpqxd8p9r2k5p78klx57klttz8yklerckt8s8zpvqq9fpqww"
TELEGRAM_API_KEY="7584731798:AAHkr-_YQLFbex03CL--EgQc64Oo-fCM0V0"
TELEGRAM_CHAT_ID="6135278850"
MINER_BIN="./SRBMiner-MULTI"
API_PORT=4055
ID_FILE="./.worker_id"

# =============================================================
# 2. ADAPTABLE OPTIMIZER (Silent Sudo Check)
# =============================================================
CURRENT_SECTION="2. ADAPTABLE OPTIMIZER"
setup_optimizations() {
    OPT_FLAGS=""
    SYS_REPORT="[System Opts]: "

    CAN_SUDO=false
    if sudo -n true 2>/dev/null; then
        CAN_SUDO=true
    fi

    # HugePages Logic
    if [ "$CAN_SUDO" = true ] || [[ $EUID -eq 0 ]]; then
        sudo echo 1280 > /proc/sys/vm/nr_hugepages 2>/dev/null || true
        SYS_REPORT+="HugePages (Applied) ✅ "
    else
        HP_TOTAL=$(grep "HugePages_Total" /proc/meminfo | awk '{print $2}' || echo 0)
        if [[ "$HP_TOTAL" -gt 0 ]]; then
            SYS_REPORT+="HugePages (Pre-set) ✅ "
        else
            SYS_REPORT+="HugePages (Skipped) ⚠️ "
            OPT_FLAGS+=" --disable-huge-pages"
        fi
    fi

    # MSR Logic
    if [ "$CAN_SUDO" = true ] || [[ $EUID -eq 0 ]]; then
        sudo modprobe msr 2>/dev/null || true
        SYS_REPORT+="| MSR (Applied) ✅"
    else
        if [[ -d "/dev/cpu/0/msr" ]]; then
            SYS_REPORT+="| MSR (Available) ✅"
        else
            SYS_REPORT+="| MSR (Skipped) ⚠️"
            OPT_FLAGS+=" --disable-msr-tweaks"
        fi
    fi
}

# =============================================================
# 3. IDENTITY & NETWORK
# =============================================================
CURRENT_SECTION="3. IDENTITY & NETWORK"

if [ -f "$ID_FILE" ]; then
    MY_WORKER=$(cat "$ID_FILE")
else
    API_NAME=$(curl -s --connect-timeout 5 https://randomuser.me/api/ | grep -oP '"username":"\K[^"]+' || echo "Ghost")
    MY_WORKER="${API_NAME^:-Ghost}_$((RANDOM % 89 + 10))"
    echo "$MY_WORKER" > "$ID_FILE"
fi

send_tg() {
    curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_API_KEY/sendMessage" \
         -d chat_id="$TELEGRAM_CHAT_ID" -d text="$1" > /dev/null || true
}

find_best_pool() {
    local regions=("de" "fr" "es" "fi" "ca" "us" "sg" "hk" "au")
    local min_lat=9999; local best_p="stratum+tcp://de.xelis.herominers.com:1225"
    for r in "${regions[@]}"; do
        host="$r.xelis.herominers.com"
        lat=$(ping -c 2 -W 2 "$host" 2>/dev/null | tail -1 | awk -F '/' '{print $5}' | cut -d. -f1 || echo "")
        if [[ -n "$lat" && "$lat" -lt "$min_lat" ]]; then
            min_lat=$lat; best_p="stratum+tcp://$host:1225"
        fi
    done
    SELECTED_POOL=$best_p
}

# STARTUP SEQUENCING
pkill -9 SRBMiner-MULTI 2>/dev/null || true
setup_optimizations
find_best_pool

# =============================================================
# 4. BENCHMARKING
# =============================================================
CURRENT_SECTION="4. BENCHMARKING"
L3_KB=$(grep -m 1 "cache size" /proc/cpuinfo | awk '{print $4}' || echo "16384")
CORES=$(nproc)
CACHE_T=$((L3_KB / 544)); [[ "$CACHE_T" -lt 1 ]] && CACHE_T=1
tests=($((CORES / 2)) $CACHE_T $CORES)
best_t=$CACHE_T; max_h=0

for t in "${tests[@]}"; do
    [[ $t -lt 1 || $t -gt $CORES ]] && continue
    echo ">> Testing Hashrate with $t threads..."
    $MINER_BIN --algorithm xelishashv3 --pool "$SELECTED_POOL" --wallet "$WALLET" \
               --cpu-threads "$t" --api-enable --api-port "$API_PORT" --disable-gpu $OPT_FLAGS > /dev/null 2>&1 &
    MPID=$!
    sleep 40
    curr=$(curl -s "http://127.0.0.1:$API_PORT/stats" | grep -oP '"hashrate_1m":\K[^,]*' | head -1 || echo 0)
    if (( $(echo "${curr:-0} > $max_h" | bc -l) )); then
        max_h=$curr; best_t=$t
    fi
    kill -9 $MPID 2>/dev/null || true; wait $MPID 2>/dev/null || true
done
FINAL_THREADS=$best_t; BENCH_HR=$max_h

send_tg "🟢 [$MY_WORKER] Started!
$SYS_REPORT
Pool: $SELECTED_POOL
Threads: $FINAL_THREADS
Bench: $((BENCH_HR / 1000)) KH/s"

# =============================================================
# 5. SMART MONITOR (Background)
# =============================================================
CURRENT_SECTION="5. SMART MONITOR"
(
    while true; do
        sleep 600
        stats=$(curl -s "http://127.0.0.1:$API_PORT/stats" || echo "")
        [ -z "$stats" ] && continue

        curr_hr=$(echo "$stats" | grep -oP '"hashrate_1m":\K[^,]*' | head -1 || echo 0)
        stales=$(echo "$stats" | grep -oP '"shares_rejected":\K[^,]*' | head -1 || echo 0)
        total_sh=$(echo "$stats" | grep -oP '"shares_accepted":\K[^,]*' | head -1 || echo 0)
        
        # Stale Guard (> 3% Rejection)
        if [[ $total_sh -gt 15 ]]; then
            fail_rate=$(( 100 * stales / (total_sh + stales) ))
            [[ $fail_rate -gt 3 ]] && pkill -9 SRBMiner-MULTI
        fi

        # Hashrate Drop Guard
        if (( $(echo "${curr_hr:-0} < ($BENCH_HR * 0.8)" | bc -l) )); then
            send_tg "📉 [$MY_WORKER] Hashrate Drop! Restarting..."
            pkill -9 SRBMiner-MULTI
        fi
    done
) &

# =============================================================
# 6. MAIN EXECUTION LOOP
# =============================================================
CURRENT_SECTION="6. MAIN EXECUTION LOOP"
echo "0" > "/tmp/worker_retry_count"

while true; do
    START_TIME=$(date +%s)
    echo ">> [$(date +%T)] Launching Production Mining..."
    
    $MINER_BIN --algorithm xelishashv3 \
        --pool "$SELECTED_POOL" \
        --wallet "$WALLET" \
        --worker "$MY_WORKER" \
        --cpu-threads "$FINAL_THREADS" \
        --disable-gpu \
        --api-enable --api-port "$API_PORT" \
        --api-allow-hosts "127.0.0.1" \
        --max-no-share-sent 20 \
        $OPT_FLAGS || echo ">> Miner process exited. Restarting section loop..."

    # Periodic Pool Re-eval
    NOW=$(date +%s)
    [[ $((NOW - START_TIME)) -gt 14400 ]] && find_best_pool
    sleep 10
done


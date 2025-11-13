# scripts-full_scan.sh
#!/usr/bin/env bash
TARGET="$1"
if [ -z "$TARGET" ]; then echo "Usage: $0 <target>"; exit 1; fi
REPORT_DIR="reports"; mkdir -p "$REPORT_DIR"
TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
OUTPUT_FILE="$REPORT_DIR/full_${TARGET//\//-}_${TIMESTAMP}.txt"
echo "[*] Running full aggressive scan on $TARGET ..."
nmap -sC -sV -O -A -T4 "$TARGET" -oN "$OUTPUT_FILE"
echo "[+] Scan finished. Saved to $OUTPUT_FILE"

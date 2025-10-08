
Step 1: Create rtsp_links.txt
```
 rtsp://user:pass@192.168.1.10:554/stream1
 rtsp://user:pass@192.168.1.11:554/stream1
 rtsp://user:pass@192.168.1.12:554/stream1
 ...
```

Step 2:-  Create Bash Script — record_rtsp.sh

```
#!/bin/bash

# Input file with RTSP links
LINK_FILE="rtsp_links.txt"
# Output directory
OUT_DIR="recordings"

# Duration in seconds (1 minute)
DURATION=60

# Create output directory if not exists
mkdir -p "$OUT_DIR"

# Counter for camera naming
i=1

while IFS= read -r rtsp_url; do
  if [[ -n "$rtsp_url" ]]; then
    echo "Recording from Camera $i..."
    # Each output filename with timestamp
    timestamp=$(date +"%Y%m%d_%H%M%S")
    output_file="${OUT_DIR}/camera_${i}_${timestamp}.mp4"

    # Run ffmpeg to record 1 minute
    ffmpeg -rtsp_transport tcp -i "$rtsp_url" -t $DURATION -c copy -y "$output_file" < /dev/null &
    # Use '&' for parallel recording; remove '&' if you prefer sequential
    ((i++))
  fi
done < "$LINK_FILE"

wait
echo "✅ All recordings completed!"
```

Step 3:- Run it

```
chmod +x record_rtsp.sh
./record_rtsp.sh
```


⚙️ Notes

Parallel Recording: The & lets all 93 cameras record simultaneously.

Ensure your system/network can handle it.

Sequential Recording: Remove the & after the ffmpeg command to record one by one.

Output Location: All videos saved in recordings/ folder.

Duration: Change DURATION=60 to adjust time (in seconds).

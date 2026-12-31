---
name: ffmpeg-batch-render-pipeline
description: Builds reliable FFmpeg batch render pipelines - shell/Python loops, parallel xargs with safe concurrency, resumable outputs, manifest logs, concat lists and one-command re-render only failures. Use when rendering dozens/hundreds of clips or variants.
---

# FFmpeg Batch Render Pipeline

Batching is **idempotent, logged, resumable, and parallel-safe**. Never run a bare `for f in *.mp4; do ffmpeg ...; done` for 200 files without skip-if-exists, per-file logs, and a failure list.

## 1. Directory Layout

```
project/
  in/                 source clips (never modified)
  out/                rendered files
  logs/               per-file .log
  failed.txt          paths that failed
  filter.txt          shared filter/filter_complex file
  render.sh           the script
```

## 2. Robust Bash Loop

```bash
#!/usr/bin/env bash
set -uo pipefail
mkdir -p out logs
: > failed.txt
shopt -s nullglob

render_one() {
  local in="$1" base out log
  base="$(basename "${in%.*}")"
  out="out/${base}.mp4"; log="logs/${base}.log"
  if [[ -s "$out" ]]; then echo "skip $base"; return 0; fi
  if ffmpeg -hide_banner -y -i "$in" \
      -filter_complex_script filter.txt \
      -map "[out]" -map "0:a?" \
      -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p -r 30 \
      -c:a aac -b:a 192k -ar 48000 -movflags +faststart \
      "$out" >"$log" 2>&1; then
    echo "ok   $base"
  else
    echo "FAIL $in" | tee -a failed.txt
  fi
}
export -f render_one

find in -type f \( -iname '*.mp4' -o -iname '*.mov' -o -iname '*.mkv' \) -print0 \
  | xargs -0 -n1 -P "${JOBS:-3}" -I{} bash -c 'render_one "$@"' _ {}
```

- **Skip-if-exists** (`-s out`): resume after a crash / interruption.
- **Per-file logs** so failures can be diagnosed without scrolling a terminal.
- `filter_complex_script` avoids quoting hell and lets the filter be language-neutral.

## 3. Parallelism Rules

- `-P` concurrency: **CPU cores / 2** to **cores - 1**; x264 itself already uses multiple threads. On a 8-core machine, `-P 3` with `-threads 4` is a good balance.
- Add `-threads 2` per job when `-P` is high; otherwise total threads oversubscribe and the machine thrashes.
- GPU encode (`h264_nvenc`) scales better with parallel jobs; keep `-P <= 4`.
- Do not exceed memory: 4K filters (blur, denoise) can use 2-4 GB per job.

## 4. Python Pipeline With Manifest

```python
import subprocess, json, pathlib, concurrent.futures as cf
inputs = sorted(pathlib.Path("in").glob("*.mp4"))
out_dir = pathlib.Path("out"); out_dir.mkdir(exist_ok=True)
manifest = []
def run(p: pathlib.Path):
    out = out_dir / f"{p.stem}.mp4"
    if out.exists() and out.stat().st_size > 1000:
        return {"in": str(p), "out": str(out), "status": "skip"}
    cmd = ["ffmpeg", "-hide_banner", "-loglevel", "error", "-y", "-i", str(p),
           "-vf", "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,fps=30",
           "-c:v", "libx264", "-crf", "18", "-preset", "medium", "-pix_fmt", "yuv420p",
           "-c:a", "aac", "-b:a", "192k", "-movflags", "+faststart", str(out)]
    r = subprocess.run(cmd, capture_output=True, text=True)
    return {"in": str(p), "out": str(out), "status": "ok" if r.returncode == 0 else "fail",
            "err": r.stderr[-400:] if r.returncode else ""}
with cf.ThreadPoolExecutor(max_workers=3) as ex:
    for res in ex.map(run, inputs):
        manifest.append(res); print(res["status"], res["in"])
json.dump(manifest, open("manifest.json", "w"), indent=2)
```

- Validate each output after render: `ffprobe -v error -show_entries format=duration -of csv=p=0 out.mp4` and compare with the input duration (tolerance 0.2s). A 0-byte or 1-frame file is a silent failure.

## 5. Concatenation After Batch

- Same codec/params: concat demuxer (fast, no re-encode):
```bash
for f in out/part_*.mp4; do echo "file '$PWD/$f'"; done > list.txt
ffmpeg -f concat -safe 0 -i list.txt -c copy final.mp4
```
- Mixed sources: concat filter + re-encode:
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex "[0:v][0:a][1:v][1:a]concat=n=2:v=1:a=1[v][a]" -map "[v]" -map "[a]" final.mp4
```
- For concat copy, all files need identical resolution, fps, and SAR or you get jumps.

## 6. Re-render Only Failures

```bash
# rerun failed list
xargs -d '\n' -a failed.txt -I{} bash -c 'render_one "$@"' _ {}
```
Or re-run the script: skip-if-exists handles the successes.

## 7. Logging and Speed Tricks

- `-loglevel warning` in logs; use `-progress pipe:1 -nostats` if you want to parse progress percentages.
- `-preset veryfast` for drafts; only the final pass uses `slow`. Two-pass ladder: draft all -> approve -> final render approved list.
- `-hwaccel auto/cuda` for decoding if the source is H.264/HEVC and you have a GPU.
- Cache the filter graph in a file once; parse errors show up in the first log file, not in all 200.

## 8. Anti-Patterns

- No skip-if-exists (crash at file 190 = full re-run).
- `-y` without checking output presence (overwrites good files).
- Unquoted paths (spaces in filenames break the loop).
- Ignoring exit codes (`|| true` inside loops hides failures).
- Running 200 jobs in parallel (thrashing, thermal throttling, timeouts).
- Assuming success: always validate output duration/size via ffprobe.
- Logging everything into one giant stdout.
- Modifying files in `in/`.

## 9. QA Checklist

1. Script has `set -uo pipefail` and quotes all paths (`"$f"`).
2. Skip-if-exists implemented; failed files listed.
3. Concurrency set (3-4 default) and per-job threads limited.
4. Each output validated for duration/size via ffprobe.
5. Manifest (JSON/CSV) records in, out, status, error.
6. Concat list uses absolute paths and `-safe 0`.
7. Rerun-on-failure command documented in the repo README.
8. A 5-file dry run passes before firing the full batch.

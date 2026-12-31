---
name: hdr-to-sdr-tone-mapping
description: Converts HDR (HLG/PQ, 10-bit) footage to SDR Rec.709 correctly - color space transforms, tone mapping operators, exposure/contrast handles, and FFmpeg zscale/tonemap pipelines. Use when editing HDR phone/camera footage or delivering SDR from an HDR master.
---

# HDR to SDR Tone Mapping

Converting HDR to SDR wrong gives either **flat washed-out grays** (no tone map) or **blown highlights and crunchy midtones** (over-aggressive). Do it with a proper color-space path: decode HDR -> linear -> tone map -> Rec.709 gamma.

## 1. Identify the Source

```bash
ffprobe -v error -select_streams v:0 -show_entries stream=pix_fmt,color_primaries,color_transfer,color_space,color_range,bit_rate -of default=nw=1 hdr.mp4
```
- HLG (iPhone/DJI): `color_transfer=arib-std-b67`, primaries `bt2020`, `yuv420p10le`.
- PQ (HDR10/Dolby-ignored): `color_transfer=smpte2084`, primaries `bt2020`, `yuv420p10le`.
- If `color_transfer=bt709` but the phone says HDR, the recording was likely "EDR/HDR display" with SDR container - still convert via Rec.709.

## 2. FFmpeg zscale + tonemap Pipeline

```bash
# HLG -> SDR Rec.709 with hable tone mapping (natural roll-off)
ffmpeg -i hdr_hlg.mov -vf "zscale=t=linear:npl=100,format=gbrpf32le,zscale=p=bt709,tonemap=tonemap=hable:desat=0,zscale=t=bt709:m=bt709:r=tv,format=yuv420p" \
  -c:v libx264 -crf 17 -preset slow -c:a copy sdr.mp4

# PQ (HDR10) -> SDR
ffmpeg -i hdr_pq.mov -vf "zscale=t=linear:npl=100,format=gbrpf32le,zscale=p=bt709,tonemap=tonemap=hable:desat=0,zscale=t=bt709:m=bt709:r=tv,format=yuv420p" sdr.mp4
```

| Tonemap operator | Look | Use |
| --- | --- | --- |
| `hable` | filmic, natural contrast | default for mixed footage |
| `mobius` | gentle, keeps highlights detail | when `hable` looks too dark |
| `reinhard` | flatter, softer | quick/soft looks |
| `clip` | hard clip (bad) | avoid |
| `linear` | no compression (blows) | avoid |

- `desat=0..2`: how much to desaturate extreme highlights (0 none, 2 full). `desat=1-2` for PQ where highlights are super-saturated.
- `npl=100`: nominal peak luminance (100 nits target); raise to 150-200 for a brighter SDR.
- `zscale=t=linear` needs an accurate input transfer; specify `pin`/`tin` if the metadata is missing: `zscale=tin=arib-std-b67:pin=bt2020:min=bt2020nc:rin=tv:t=linear:npl=100`.
- `format=gbrpf32le` forces 32-bit float before tonemap (prevents banding/precision loss).

## 3. Resolve Color Space Transform (GUI)

1. `Color Space Transform` OFX at the start of the node tree: Input: `Rec.2020 / HLG or ST2084 / 10-bit`; Output: `DaVinci Wide Gamut / Linear`.
2. `Tone Mapper` OFX (or `Gamut Mapping` in Color Management): set input/output gamut, peak luminance (1000-4000 nits for PQ; 1000 for HLG), tone mapping `Hable` or `DaVinci`.
3. Continue grading in Rec.709/Rec.1886 gamma 2.4 output.
4. Or in Project Settings: Color Management -> `DaVinci YRGB Color Managed`, HDR10/HLG input -> SDR Rec.709 output with tone mapping.

## 4. Manual Exposure Remap (if not using a tonemap)

- Exposure: pull highlights down 1.5-2.5 stops using `Highlight Recovery` (gives detail back in the 1000-nit clouds).
- Highlights: roll off with the curve shoulder (soft clip).
- Midtones: raise gamma 0.05-0.15 to restore normal brightness.
- Saturation: HDR->SDR compresses chroma -> pull saturation to ~0.9-1.0 and re-add selectively (skin, brand colors).

## 5. QC Against the HDR Version

- Compare SDR frames against the HDR waveform: peaks should roll off at <= 100 IRE, blacks not crushed.
- Check banding in skies: add deband/dither + 3-5% grain after tonemap.
- Skin tones: vectorscope skin line, midtones 45-65 IRE.
- Whites: a white wall should read ~85-95 IRE, not gray and not clipped.

## 6. Deliveries

- SDR master: H.264/HEVC 8-bit yuv420p, `color_primaries=bt709`, `color_transfer=bt709`, `color_space=bt709`, tagged via `-color_primaries bt709 -color_trc bt709 -colorspace bt709 -color_range tv`.
- HDR master (if required): HEVC 10-bit, `-pix_fmt yuv420p10le -color_primaries bt2020 -color_trc smpte2084 -colorspace bt2020nc -color_range tv -x265-params "hdr-opt=1:repeat-headers=1:colorprim=bt2020:transfer=smpte2084:colormatrix=bt2020nc:master-display=...:max-cll=1000,400"`.
- Platform SDR (YouTube/TikTok): tonemap to Rec.709 is safe; uploading HDR to platforms often gives inconsistent results on mobile.

## 7. Anti-Patterns

- Dropping HDR into a Rec.709 timeline without conversion (flat log-like image, wrong colors).
- Applying a LUT designed for HDR to SDR (or vice versa).
- `tonemap=clip` (destroys highlight detail).
- Skipping the `format=gbrpf32le` step (precision loss, banding).
- Using `desat=0` on PQ (neon highlights).
- Leaving `color_transfer` metadata as `smpte2084` on an SDR file (players tone-map it again).
- Not checking the master on a calibrated SDR display.
- Grading SDR by eye only against the phone's HDR screen (1000 nits vs 100 nits).

## 8. QA Checklist

1. `ffprobe` confirms source transfer (HLG vs PQ) and primaries (bt2020, 10-bit).
2. zscale pipeline: linear -> tonemap (hable/mobius) -> bt709 tv range -> yuv420p.
3. `desat=1-2` for PQ; `npl=100-150` tuned to taste.
4. Highlights roll off <= 100 IRE; no clipped sky; shadows >= 4-5 IRE.
5. Skin on the vectorscope skin line; saturation 0.9-1.0.
6. Banding check in gradients; grain 3-5% if needed.
7. Output metadata: `bt709/bt709/bt709`, range tv.
8. Compare SDR and HDR (tone-mapped viewer) side by side for the key frames.

# CHANGELOG

- v0.1（2026-11-01）：第一版。三条参考片拆出来的剪辑逻辑，找片、下片、转写、渲染、自查的工具，加《星际穿越》v4 的范例。
- v0.2（2026-12-12）：渲染加速（`scripts/render.py`）：压视频按 NVIDIA（h264_nvenc）→ AMD（h264_amf）→ Intel（h264_qsv）→ Mac（h264_videotoolbox）→ CPU（libx264）的顺序，每个先真的压 8 帧试，第一个成功的就用；显卡编码的画质参数调到不低于原来 libx264 的同档。环境变量 `RENDER_ENC=libx264` 指定编码器（回到原来的方式）。

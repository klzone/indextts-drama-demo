# IndexTTS-2.5 MLX 中文短剧配音测试（v3）

v3 改动：陆明改用官方示例真人参考 voice_07，三句重配，全片 90.2 秒；备选低沉戏剧声线版在全片-v3b.mp3。

v2 改动：旁白、苏晚、顾沉改用 IndexTTS 官方 Demo 中的真人参考录音（voice_06 / voice_09 / voice_12），其余四个角色沿用 edge-tts 参考。全片 93.0 秒，旧版保存在 `深夜来电-全片-v1.mp3`。

在线试听：https://klzone.github.io/indextts-drama-demo/

- 16 句对白，7 个角色音色
- 《深夜来电》v3 全片 90.2 秒，MP3 160k
- 本机 Apple M6 Mac mini（16GB）推理，权重与缓存都在外置 2T 盘

## 本目录

- `index.html` 试听页
- `深夜来电-全片.mp3` 混音成片
- `lines/` 16 句单句 MP3
- `report.json` 每句的合成耗时与实时率 RTF
- `asr.json` Whisper large-v3-turbo 转写校验结果

## 复现

工程在 `/Volumes/2T游戏/IndexTTS`：

```bash
export HF_HOME=/Volumes/2T游戏/IndexTTS/models
export UV_CACHE_DIR=/Volumes/2T游戏/IndexTTS/uv-cache
export TMPDIR=/Volumes/2T游戏/IndexTTS/tmp
cd /Volumes/2T游戏/IndexTTS
uv run --with index-tts-2.5-mlx python run_drama.py --tag full
```

参考音频用 edge-tts 生成在 `refs/`，台本在 `run_drama.py` 的 `LINES`。


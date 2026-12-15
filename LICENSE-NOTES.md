# التراخيص والتأكد من اللينكات

كل أداة في المستودع ده اتفتحت صفحتها على GitHub واتأكدنا إنها موجودة، والترخيص مكتوب من صفحة المستودع نفسها.

**تاريخ التأكد:** 14 ديسمبر 2026

## الأدوات المعتمدة

| # | الأداة | المستودع | الترخيص |
|---|---|---|---|
| 1 | Ollama | https://github.com/ollama/ollama | MIT License |
| 2 | llama.cpp | https://github.com/ggml-org/llama.cpp | MIT License |
| 3 | LangChain | https://github.com/langchain-ai/langchain | MIT License |
| 4 | CrewAI | https://github.com/crewAIInc/crewAI | MIT License |
| 5 | Whisper | https://github.com/openai/whisper | MIT License |
| 6 | faster-whisper | https://github.com/SYSTRAN/faster-whisper | MIT License |
| 7 | whisper.cpp | https://github.com/ggml-org/whisper.cpp | MIT License |
| 8 | stable-ts | https://github.com/jianfch/stable-ts | MIT License |
| 9 | Piper | https://github.com/OHF-Voice/piper1-gpl | GNU General Public License v3.0 |
| 10 | eSpeak NG | https://github.com/espeak-ng/espeak-ng | GNU General Public License v3.0 |
| 11 | RVC WebUI | https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI | MIT License |
| 12 | Demucs | https://github.com/facebookresearch/demucs | MIT License |
| 13 | noisereduce | https://github.com/timsainb/noisereduce | MIT License |
| 14 | Pedalboard | https://github.com/spotify/pedalboard | GNU General Public License v3.0 |
| 15 | SpeechBrain | https://github.com/speechbrain/speechbrain | Apache License 2.0 |
| 16 | ComfyUI | https://github.com/comfyanonymous/ComfyUI | GNU General Public License v3.0 |
| 17 | Diffusers | https://github.com/huggingface/diffusers | Apache License 2.0 |
| 18 | InvokeAI | https://github.com/invoke-ai/InvokeAI | Apache License 2.0 |
| 19 | IOPaint | https://github.com/Sanster/IOPaint | Apache License 2.0 |
| 20 | rembg | https://github.com/danielgatis/rembg | MIT License |
| 21 | backgroundremover | https://github.com/nadermx/backgroundremover | MIT License |
| 22 | OpenCV | https://github.com/opencv/opencv | Apache License 2.0 |
| 23 | chaiNNer | https://github.com/chaiNNer-org/chaiNNer | GNU General Public License v3.0 |
| 24 | FFmpeg | https://github.com/FFmpeg/FFmpeg | LGPL-2.1+ (وبعض الأجزاء GPL-2.0+) |
| 25 | MoviePy | https://github.com/Zulko/moviepy | MIT License |
| 26 | pyvideotrans | https://github.com/jianchang512/pyvideotrans | GNU General Public License v3.0 |
| 27 | SubtitleEdit | https://github.com/SubtitleEdit/SubtitleEdit | MIT License |
| 28 | ffsubsync | https://github.com/smacke/ffsubsync | MIT License |
| 29 | auto-subtitle | https://github.com/m1guelpf/auto-subtitle | MIT License |
| 30 | srt | https://github.com/cdown/srt | MIT License |
| 31 | ffmpeg-python | https://github.com/kkroening/ffmpeg-python | Apache License 2.0 |
| 32 | Manim | https://github.com/ManimCommunity/manim | MIT License |
| 33 | Shotcut | https://github.com/mltframework/shotcut | GNU General Public License v3.0 |

FFmpeg: صفحة المستودع بتقول `Other` لأن الترخيص مزيج. صفحة FFmpeg الرسمية بتوضح إنه LGPL-2.1 أو أحدث، مع أجزاء اختيارية بترخيص GPL-2.0 أو أحدث: https://ffmpeg.org/legal.html

## أدوات اتشافت واتستبعدت

دي أدوات كويسة، بس ترخيصها مش من التلاتة المسموحين هنا، فمتضفتهاش عشان القاعدة تفضل نضيفة:

| الأداة | سبب الاستبعاد |
|---|---|
| Coqui TTS | Mozilla Public License 2.0 (مش من التلاتة) |
| AUTOMATIC1111 stable-diffusion-webui | AGPL-3.0 |
| Upscayl | AGPL-3.0 |
| WhisperX | BSD-2-Clause |
| Open WebUI | ترخيص مخصص (Other) |
| LiteLLM | ترخيص مخصص (Other) |
| DeepFilterNet | ترخيص مزدوج (Other) |
| Pillow | ترخيص HPND |
| ImageMagick | ترخيص مخصص (Other) |
| AutoGPT | الترخيص مش ظاهر على الصفحة، فمش معتمد |

## قواعد إضافة أداة جديدة

1. مجانية ومفتوحة المصدر، ترخيصها MIT أو Apache-2.0 أو GPL.
2. المستودع شغال (مش مؤرشف) وموجود فعلاً.
3. لينك المستودع الرسمي، مش لينك تحميل من موقع تالت.
4. مفيش أي مفاتيح أو كلمات سر في الملفات.

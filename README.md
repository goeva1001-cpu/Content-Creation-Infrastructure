# البنية التحتية لصناعة المحتوى

المستودع ده هو قاعدة الشغل بتاعتك في المحتوى. جواه كل الأدوات المجانية مفتوحة المصدر اللي محتاجها عشان تطلع فيديو كامل من أول الفكرة لحد آخر تصدير، مرتبة في مجلدات، وكل واحدة ليها صفحة شرح بالمصري وبمثال جاهز تنسخه وتشغله.

القاعدة الأساسية: **كله مجاني ومفتوح المصدر**. مفيش أداة مدفوعة، مفيش نسخة تجريبية، مفيش اشتراك. التراخيص المسموح بيها هنا: MIT أو Apache-2.0 أو GPL.

## إزاي بتشتغل الدورة كلها

| المرحلة | المجلد | بيعمل إيه |
|---|---|---|
| 1 | `Scripts` | الفكرة، البحث، وكتابة السكربت |
| 2 | `Audio` | تحويل السكربت لصوت، تنضيف الصوت، تفريغ الكلام لنص |
| 3 | `Visuals` | توليد الصور، شيل الخلفية، تجهيز المقاسات |
| 4 | `Video_Automation` | تجميع الصوت والصور، الترجمة، التصدير |

1. **Scripts** — بتطلع الفكرة، بتجمع البحث، وبتكتب السكربت.
2. **Audio** — بتحوّل السكربت لصوت (TTS)، بتنضّف الصوت، وبتفرّغ الكلام المكتوب لملف نص (Whisper).
3. **Visuals** — بتولّد الصور، بتشيل الخلفية، وبتجهّز الصور بمقاسات صح.
4. **Video_Automation** — بتجمع الصوت مع الصور، بتطلع الترجمة، وبتولّع الترجمة على الفيديو، وبتصدّر الفيديو النهائي بـ FFmpeg.

مجلد **Workflows** فيه وصفات جاهزة كاملة (وصفة لكل نوع محتوى) بتمشي على الأربع مراحل بالترتيب. لو مستعجل، ابدأ من هناك.

## المجلدات

| المجلد | فيه إيه | أمثلة على الأدوات |
|---|---|---|
| `Scripts/` | توليد الأفكار، البحث، كتابة السكربت | Ollama, llama.cpp, LangChain, CrewAI |
| `Audio/` | تحويل النص لصوت، تنضيف الصوت، تحويل الصوت لنص | Whisper, faster-whisper, Piper, Demucs, noisereduce |
| `Visuals/` | توليد صور، شيل خلفية، معالجة صور | ComfyUI, Diffusers, rembg, OpenCV, chaiNNer |
| `Video_Automation/` | تركيب فيديو، ترجمة، حرق الترجمة، تصدير | FFmpeg, MoviePy, stable-ts, pyvideotrans |
| `Workflows/` | وصفات كاملة جاهزة للاستخدام | 4 وصفات |
| `SETUP.md` | تنصيب البرامج من الصفر خطوة بخطوة | — |
| `LICENSE-NOTES.md` | جدول كل أداة بترخيصها ولينكها وتاريخ التأكد | — |

## الأدوات كلها في جدول واحد

كل اللينكات دي اتفتحت واتأكدنا منها بتاريخ **14 ديسمبر 2026**، والترخيص مكتوب من صفحة المستودع نفسها.

### Scripts

| الأداة | بتعمل إيه | الترخيص | اللينك |
|---|---|---|---|
| Ollama | بتشغّل موديلات لغوية (LLM) على جهازك بأمر واحد. مفيدة للأفكار والمسودات بدون إنترنت | MIT | https://github.com/ollama/ollama |
| llama.cpp | نفس الفكرة بس أخف وأسرع، بتشتغل على أجهزة ضعيفة | MIT | https://github.com/ggml-org/llama.cpp |
| LangChain | مكتبة بتوصل الموديل بالأدوات والملفات (مثلاً: اقرأ ملف بحث واكتب منه) | MIT | https://github.com/langchain-ai/langchain |
| CrewAI | بتخلي كذا "وكيل" يشتغلوا مع بعض: واحد يبحث وواحد يكتب وواحد يراجع | MIT | https://github.com/crewAIInc/crewAI |

### Audio

| الأداة | بتعمل إيه | الترخيص | اللينك |
|---|---|---|---|
| Whisper | تحويل الكلام لـ نص (تفريغ) بأعلى دقة، وبيطلع ترجمة SRT | MIT | https://github.com/openai/whisper |
| faster-whisper | نفس Whisper بس أسرع وأخف على الذاكرة | MIT | https://github.com/SYSTRAN/faster-whisper |
| whisper.cpp | نفس Whisper بلغة C++، بيشتغل على أجهزة بدون كارت شاشة قوي | MIT | https://github.com/ggml-org/whisper.cpp |
| stable-ts | بيظبط توقيت الترجمة على الكلام بالظبط (forced alignment) | MIT | https://github.com/jianfch/stable-ts |
| Piper | تحويل النص لصوت بشري سريع وبيشتغل على الجهاز | GPL-3.0 | https://github.com/OHF-Voice/piper1-gpl |
| eSpeak NG | صوت بديل خفيف جداً بيدعم أكتر من 100 لغة (صوته روبوتي بس مفيد كاحتياطي) | GPL-3.0 | https://github.com/espeak-ng/espeak-ng |
| RVC WebUI | تحويل صوت لصوت تاني (voice conversion) بتدريب على دقايق من الصوت | MIT | https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI |
| Demucs | بيفصل الأغنية لدرامز وباس وغنا وموسيقى (مفيد تشيل الموسيقى من تسجيل) | MIT | https://github.com/facebookresearch/demucs |
| noisereduce | بيشيل الضوضاء والوش من التسجيل | MIT | https://github.com/timsainb/noisereduce |
| Pedalboard | معالجة صوت بالكود: إيكولايزر، ضغط، ريفيرب، وتصدير | GPL-3.0 | https://github.com/spotify/pedalboard |
| SpeechBrain | صندوق أدوات صوت متكامل (بصمة صوت، فصل متكلمين، تحويل صوت) | Apache-2.0 | https://github.com/speechbrain/speechbrain |

### Visuals

| الأداة | بتعمل إيه | الترخيص | اللينك |
|---|---|---|---|
| ComfyUI | توليد صور بالـ nodes، أوضح وأقوى واجهة مجانية لتوليد الصور | GPL-3.0 | https://github.com/comfyanonymous/ComfyUI |
| Diffusers | مكتبة بايثون لتوليد الصور والفيديو بالكود | Apache-2.0 | https://github.com/huggingface/diffusers |
| InvokeAI | واجهة كاملة لتوليد الصور مع تحكم دقيق | Apache-2.0 | https://github.com/invoke-ai/InvokeAI |
| IOPaint | بيشيل أي حاجة من الصورة (شخص، عيب، نص) ويملا مكانها | Apache-2.0 | https://github.com/Sanster/IOPaint |
| rembg | شيل خلفية الصورة بأمر واحد | MIT | https://github.com/danielgatis/rembg |
| backgroundremover | شيل الخلفية من صورة أو فيديو من الـ command line | MIT | https://github.com/nadermx/backgroundremover |
| OpenCV | مكتبة معالجة الصور والفيديو الأساسية (قص، مقاس، تحسين) | Apache-2.0 | https://github.com/opencv/opencv |
| chaiNNer | برنامج بواجهة لسلسلة معالجة صور (تكبير، تنضيف، تحويل) | GPL-3.0 | https://github.com/chaiNNer-org/chaiNNer |

### Video_Automation

| الأداة | بتعمل إيه | الترخيص | اللينك |
|---|---|---|---|
| FFmpeg | الأداة الأساسية: قص، دمج، تحويل صيغ، حرق ترجمة، ضغط | LGPL-2.1+ / GPL-2.0+ | https://github.com/FFmpeg/FFmpeg |
| MoviePy | تحرير فيديو بالبايثون (تجميع صور + صوت + نص) | MIT | https://github.com/Zulko/moviepy |
| pyvideotrans | ترجمة فيديو لدغة تانية مع دبلجة وترجمة مدمجة | GPL-3.0 | https://github.com/jianchang512/pyvideotrans |
| SubtitleEdit | برنامج تحرير ترجمات كامل (تصحيح، مزامنة، ترجمة) | MIT | https://github.com/SubtitleEdit/SubtitleEdit |
| ffsubsync | بيظبط توقيت ترجمة موجودة على الفيديو تلقائياً | MIT | https://github.com/smacke/ffsubsync |
| auto-subtitle | بيطلع ترجمة ويحطها على الفيديو تلقائياً | MIT | https://github.com/m1guelpf/auto-subtitle |
| srt | مكتبة صغيرة لتعديل ودمج ملفات الترجمة بالكود | MIT | https://github.com/cdown/srt |
| ffmpeg-python | بتخليك تستخدم FFmpeg من بايثون بسهولة | Apache-2.0 | https://github.com/kkroening/ffmpeg-python |
| Manim | رسوم متحركة وشرح رياضي بالكود | MIT | https://github.com/ManimCommunity/manim |
| Shotcut | برنامج مونتاج كامل بواجهة (للقطات اللي محتاجة إيد) | GPL-3.0 | https://github.com/mltframework/shotcut |

> ملاحظة على FFmpeg: ترخيصه LGPL-2.1+، وبعض الأجزاء الاختيارية بترخيص GPL-2.0+. مجاني ومفتوح بالكامل ومفيش نسخة مدفوعة منه. التفاصيل: https://ffmpeg.org/legal.html

## ابدأ منين

1. افتح `SETUP.md` ونصّب حاجتين بس في الأول: **FFmpeg** و **Whisper**. دول لوحدهم بيغطوا 80% من الشغل.
2. افتح `Workflows/README.md` واختار الوصفة اللي شبه المحتوى اللي بتعمله.
3. امشي على خطوات الوصفة. أي أداة تانية تنصّبها وقت ما تحتاجها بس.

## قاعدة مهمة

الملفات دي فيها أسماء أدوات وأوامر جاهزة. مفيش فيها أي كلمة سر ولا مفتاح ولا توكن، ومتعمّد إنها تفضل كده. لو حبيت تضيف حاجة، ضيف أدوات من نفس النوع (مجانية ومفتوحة المصدر) وتأكد من الترخيص قبل ما تضيفها.

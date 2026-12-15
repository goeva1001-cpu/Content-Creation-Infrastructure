# التنصيب من الصفر

مش محتاج تفهم كل حاجة هنا. نفّذ الخطوات بالترتيب، ولو حاجة وقفت قول لي وأنا أظبطها معاك.

## أول حاجة: إيه هو الـ Terminal

الـ Terminal ده شباك بتكتب فيه أمر وينفّذ. على ويندوز اسمه **PowerShell** أو **Command Prompt**، وعلى ماك اسمه **Terminal**، وعلى لينكس **Terminal** برضه. كل الأوامر في المستودع ده بتتكتب هناك وتتنسخ زي ما هي.

قاعدة واحدة: انسخ السطر كامل، الصقه، واضغط Enter.

## 1. FFmpeg (الأهم، نصّبه الأول)

FFmpeg هو اللي بيقص ويدمج ويحوّل ويحرق الترجمة.

**ويندوز:**
1. نزّل النسخة من https://www.gyan.dev/ffmpeg/builds/ (اختار `release essentials`).
2. فك الضغط في `C:\ffmpeg`.
3. أضف `C:\ffmpeg\bin` للـ PATH: اكتب في البحث `Environment Variables` → `Path` → `Edit` → `New` → الصق المسار → OK.
4. اقفل الـ Terminal وافتحه من جديد واكتب:
```
ffmpeg -version
```
لو طلع رقم إصدار، يبقى تم.

**ماك:** لو عندك Homebrew:
```
brew install ffmpeg
```

**لينكس (أوبونتو/دبيان):**
```
sudo apt update && sudo apt install ffmpeg
```

## 2. Python

كتير من الأدوات مكتوبة ببايثون.

- نزّل Python 3.10 أو أحدث من https://www.python.org/downloads/ وعلى ويندوز علّم على **Add Python to PATH** وقت التنصيب.
- اتأكد:
```
python --version
```
لو ماك/لينكس بيكتب `python3` بدل `python`، استخدم `python3` في كل الأوامر.

## 3. Whisper (تحويل الكلام لنص)

الأسهل هو نسخة faster-whisper لأنها أسرع:

```
pip install faster-whisper
```

أو نسخة OpenAI الأصلية (أوامر أبسط):

```
pip install -U openai-whisper
```

محتاج كمان FFmpeg يكون متنصّب قبلها (خطوة 1).

## 4. أدوات الصور

```
pip install rembg
pip install opencv-python
pip install diffusers transformers accelerate
```

## 5. تحرير الفيديو بالبايثون

```
pip install moviepy
```

## 6. الصوت

```
pip install noisereduce pedalboard
```

## حاجات بتتنصّب كبرامج مش أوامر

- **ComfyUI** — واجهة توليد صور: https://github.com/comfyanonymous/ComfyUI (فيه تعليمات تنصيب على صفحته).
- **chaiNNer** — معالجة صور بواجهة: https://github.com/chaiNNer-org/chaiNNer
- **Shotcut** — مونتاج: https://github.com/mltframework/shotcut
- **SubtitleEdit** — تحرير ترجمة (ويندوز): https://github.com/SubtitleEdit/SubtitleEdit
- **pyvideotrans** — ترجمة ودبلجة فيديو: https://github.com/jianchang512/pyvideotrans
- **Ollama** — موديلات لغوية على جهازك: https://github.com/ollama/ollama

## نصيحة

متـنصّبش كله في يوم واحد. نصّب FFmpeg و Whisper، اشتغل بيهم أسبوع، وبعدين زوّد اللي تحتاجه فعلاً.

## لو حصلت مشكلة

- `command not found` أو `not recognized` → البرنامج مش في الـ PATH، أو محتاج تقفل الـ Terminal وتفتحه من جديد.
- `No module named ...` → الأمر بتاع `pip install` مش اتنفّذ. نفّذه تاني.
- الموديلات الكبيرة محتاجة مساحة على القرص (من 1 لـ 10 جيجا حسب الموديل). ابدأ بالموديلات الصغيرة.

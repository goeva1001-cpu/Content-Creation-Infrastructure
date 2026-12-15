# وصفات جاهزة

كل وصفة بتاخدك من أول خطوة لآخر خطوة، بالأوامر. انسخها زي ما هي وغيّر أسماء الملفات بس.

## تنظيم المشروع

قبل ما تبدأ أي مشروع، اعمل مجلد بالشكل ده:

```
projects/اسم-المشروع/
  script.txt      ← السكربت
  audio/          ← الصوت
  images/         ← الصور
  subs/           ← الترجمة
  out/            ← الفيديو النهائي
```

بكده أي مشروع جديد بتبدأه بنفس الشكل، ومش بتدوّر على الملفات.

## الوصفات

| # | الوصفة | بتستخدم إيه | الوقت التقريبي |
|---|---|---|---|
| 01 | فيديو قصير من فكرة (ريلز / شورتس / تيك توك) | Scripts → Audio → Visuals → Video | 30–45 دقيقة |
| 02 | تعليق صوتي من نص جاهز | Audio + FFmpeg | 10 دقايق |
| 03 | فيديو طويل → مقاطع قصيرة | Whisper + FFmpeg | 20 دقيقة |
| 04 | صورة مصغّرة + عنوان | Visuals + OpenCV | 10 دقايق |

---

## 01 — فيديو قصير من فكرة

**المرحلة 1: السكربت** (`Scripts/templates.md` قالب 01 ثم 03)
- اختار فكرة واحدة.
- اكتب السكربت بصيغة `[الصوت] النص / [الصورة] وصف المشهد`.
- احفظه في `projects/<name>/script.txt`.

**المرحلة 2: الصوت** (`Audio/templates.md` قالب 01 ثم 02)
```
cd projects/<name>
piper --model ar_JO-kareem-medium.onnx --output_file audio/voice_raw.wav < script.txt
ffmpeg -i audio/voice_raw.wav -af "loudnorm=I=-16:TP=-1.5:LRA=11" -ar 48000 audio/voice_final.wav
```
اتأكد من طول الصوت:
```
ffprobe -v error -show_entries format=duration -of csv=p=0 audio/voice_final.wav
```

**المرحلة 3: الصور** (`Visuals/templates.md` قالب 01 ثم 03)
- ولّد أو هات صورة لكل مشهد في السكربت.
- حطّها في `images/` بالمقاس 1080×1920.

**المرحلة 4: الترجمة** (`Video_Automation/templates.md` قالب 01)
```
whisper audio/voice_final.wav --model medium --language ar --output_format srt --output_dir subs
```

**المرحلة 5: التجميع والتصدير**
```
python -c "from moviepy.editor import ImageClip, AudioFileClip, concatenate_videoclips
import glob
audio=AudioFileClip('audio/voice_final.wav')
imgs=sorted(glob.glob('images/*.jpg'))
per=audio.duration/len(imgs)
clips=[ImageClip(i).set_duration(per) for i in imgs]
v=concatenate_videoclips(clips, method='compose').set_audio(audio)
v.write_videofile('out/raw.mp4', fps=30, codec='libx264', audio_codec='aac')"

ffmpeg -i out/raw.mp4 -vf "subtitles=subs/voice_final.srt:force_style='FontName=Arial,FontSize=20,Outline=2,MarginV=140'" -c:v libx264 -crf 20 -preset medium -c:a aac -b:a 192k -movflags +faststart out/final.mp4
```

**آخر خطوة:** اتفرج على `out/final.mp4` على الموبايل قبل النشر.

---

## 02 — تعليق صوتي من نص جاهز

```
mkdir -p projects/vo/audio && cd projects/vo
```
1. حط النص في `script.txt`.
2. حوّله لصوت (Piper أو eSpeak من `Audio/templates.md` قالب 01).
3. نضّفه وظبط مستواه (قالب 02).
4. صدّر MP3 لو محتاج:
```
ffmpeg -i audio/voice_final.wav -c:a libmp3lame -b:a 192k audio/voiceover.mp3
```

---

## 03 — فيديو طويل → مقاطع قصيرة

1. استخرج الصوت من الفيديو الطويل:
```
ffmpeg -i long.mp4 -vn -ac 1 -ar 16000 audio.wav
```
2. فرّغه بترجمة موقوتة:
```
whisper audio.wav --model medium --language ar --output_format srt
```
3. افتح ملف الترجمة واختار 3–5 جمل قوية (الفكرة الكاملة في 30–60 ثانية).
4. اقص المقطع من الفيديو بالفيديو والصوت مع بعض:
```
ffmpeg -ss 00:12:30 -to 00:13:10 -i long.mp4 -c:v libx264 -crf 20 -c:a aac clip1.mp4
```
> `-ss` وقت البداية و`-to` وقت النهاية. خدهم من الترجمة.
5. حوّله لمقاس طولي مع خلفية سوداء لو الأصل أفقي:
```
ffmpeg -i clip1.mp4 -vf "scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2:color=black" -c:v libx264 -crf 20 -c:a aac clip1_vertical.mp4
```
6. اقطع الترجمة على نفس المقطع (لو محتاج) بـ `srt`:
```
python -c "import srt, datetime
subs=list(srt.parse(open('audio.srt').read()))
start=datetime.timedelta(minutes=12, seconds=30)
out=[srt.Subtitle(index=i+1, start=s.start-start, end=s.end-start, content=s.content) for i,s in enumerate(subs) if s.start>=start and s.end<=start+datetime.timedelta(seconds=40)]
open('clip1.srt','w').write(srt.compose(out))"
```
7. ادمج الترجمة واحرقها (قالب 01 في `Video_Automation/templates.md`).

---

## 04 — صورة مصغّرة + عنوان

1. اختار صورة قوية أو ولّدها (`Visuals/templates.md` قالب 01).
2. شيل الخلفية لو محتاج (قالب 02).
3. غيّر المقاس لـ 1280×720 (قالب 03، بس غيّر الأرقام).
4. اكتب 3–4 كلمات بس على الصورة، بخط تقيل، وتباين عالي.
5. اتفرج عليها مصغّرة على الموبايل: لو مش مقروءة، كبّر النص أو قلّله.

---

## قاعدة عامة

لو وصفة مشيت معاك، احفظ نسخة منها في مجلد المشروع باسم `README.md` مع التعديلات اللي عملتها. كده المشروع الجاي بيبدأ من اللي اشتغل فعلاً، مش من الصفر.

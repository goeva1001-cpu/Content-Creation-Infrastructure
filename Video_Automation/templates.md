# قوالب جاهزة — Video_Automation

## 01 — الترجمة

توليد ترجمة من الصوت (Whisper):
```
ffmpeg -i input.mp4 -vn -ac 1 -ar 16000 audio.wav
whisper audio.wav --model medium --language ar --output_format srt
```

مزامنة ترجمة موجودة (ffsubsync):
```
ffs video.mp4 -i subs.srt -o subs_synced.srt
```

حرق الترجمة على الفيديو:
```
ffmpeg -i video.mp4 -vf "subtitles=subs.srt:force_style='FontName=Arial,FontSize=22,Outline=2,Shadow=0,MarginV=60'" -c:a copy video_subbed.mp4
```
> حجم الخط بيتغير حسب المقاس. للريلز الطولي جرّب `FontSize=20` و`MarginV=120`.

## 02 — تجميع فيديو من صور + صوت (MoviePy)

```
python -c "from moviepy.editor import ImageClip, AudioFileClip, concatenate_videoclips
import glob
audio=AudioFileClip('voice_final.wav')
imgs=sorted(glob.glob('images/*.jpg'))
per=audio.duration/len(imgs)
clips=[ImageClip(i).set_duration(per).resize((1080,1920)) for i in imgs]
v=concatenate_videoclips(clips, method='compose').set_audio(audio)
v.write_videofile('video_raw.mp4', fps=30, codec='libx264', audio_codec='aac')"
```
> `resize((1080,1920))` بيمطّط الصورة. الأحسن تجهّز الصور بالمقاس الصح من `Visuals/templates.md` قالب 03.

## 03 — التصدير والضغط

يوتيوب عادي (1920×1080):
```
ffmpeg -i video_raw.mp4 -vf "scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2" -c:v libx264 -crf 20 -preset medium -c:a aac -b:a 192k -movflags +faststart final_1080p.mp4
```

ريلز / شورتس / تيك توك (1080×1920):
```
ffmpeg -i video_raw.mp4 -vf "scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2" -c:v libx264 -crf 20 -preset medium -c:a aac -b:a 192k -movflags +faststart final_vertical.mp4
```

دمج أكتر من مقطع:
```
printf "file 'part1.mp4'\nfile 'part2.mp4'\n" > list.txt
ffmpeg -f concat -safe 0 -i list.txt -c copy merged.mp4
```

إضافة موسيقى خلفية بمستوى واطي:
```
ffmpeg -i video.mp4 -i music.mp3 -filter_complex "[1:a]volume=0.12[m];[0:a][m]amix=inputs=2:duration=first:dropout_transition=3[a]" -map 0:v -map "[a]" -c:v copy -c:a aac final.mp4
```

## 04 — ترجمة ودبلجة لدغة تانية (pyvideotrans)

برنامج بواجهة: تحمّل الفيديو → تختار الدغة الأصلية والهدف → بيطلع ترجمة وصوت مدبلج. التفاصيل على صفحة المستودع.

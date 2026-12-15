# قوالب جاهزة — Audio

## 01 — تحويل السكربت لصوت (TTS)

**Piper** (سريع، بيشتغل على الجهاز):
```
piper --model ar_JO-kareem-medium.onnx --output_file voice.wav < script.txt
```
> اسم الموديل بيتغير حسب الموديل اللي نزّلته من صفحة Piper. نزّل موديل عربي وحدد مساره.

**eSpeak NG** (احتياطي):
```
espeak-ng -v ar -s 150 -w voice_raw.wav -f script.txt
```
> `-s 150` سرعة الكلام. قلّل الرقم لو عايز أبطأ.

## 02 — تنضيف الصوت وتظبيطه

شيل الوش (noisereduce):
```
python -c "import noisereduce as nr, soundfile as sf; d,sr=sf.read('voice_raw.wav'); out=nr.reduce_noise(y=d, sr=sr); sf.write('voice_clean.wav', out, sr)"
```

ظبط النغمة والمستوى (Pedalboard):
```
python -c "from pedalboard import Pedalboard, Compressor, HighpassFilter, Gain; from pedalboard.io import AudioFile
with AudioFile('voice_clean.wav') as f:
    audio=f.read(f.frames); sr=f.samplerate
board=Pedalboard([HighpassFilter(cutoff_frequency_hz=80), Compressor(threshold_db=-18, ratio=3), Gain(gain_db=2)])
with AudioFile('voice_mix.wav','w',sr) as o:
    o.write(board(audio, sr))"
```

تثبيت المستوى النهائي بـ FFmpeg (يخلي الصوت مناسب لكل المنصات):
```
ffmpeg -i voice_mix.wav -af "loudnorm=I=-16:TP=-1.5:LRA=11" -ar 48000 voice_final.wav
```

## 03 — تفريغ صوت أو فيديو لنص + ترجمة

استخراج الصوت من فيديو الأول (Whisper بيشتغل أحسن على WAV أحادي):
```
ffmpeg -i input.mp4 -vn -ac 1 -ar 16000 audio.wav
```

تفريغ بـ Whisper:
```
whisper audio.wav --model medium --language ar --output_format srt
```

أو faster-whisper:
```
python -c "from faster_whisper import WhisperModel
m=WhisperModel('medium')
segs,info=m.transcribe('audio.wav', language='ar', vad_filter=True)
open('out.srt','w').write(''.join(f'{i+1}\n{s.start:.3f} --> {s.end:.3f}\n{s.text.strip()}\n\n' for i,s in enumerate(segs)))"
```

توقيت أدق لكل كلمة (stable-ts):
```
stable-ts audio.wav --model medium --language ar -o subs.srt
```

## 04 — شيل الموسيقى من تسجيل (Demucs)

```
demucs --two-stems=vocals track.mp3
```
بيطلع مجلد فيه `vocals.wav` (الصوت) و `no_vocals.wav` (الموسيقى).

## 05 — تحويل الصوت لصوت تاني (RVC)

RVC برنامج بواجهة. الخطوات: نزّل موديل صوت (أو درّب واحد على دقايق من الصوت) → حمّل ملف الصوت → اختار الموديل → Convert. التفاصيل على صفحة المستودع.

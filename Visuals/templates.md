# قوالب جاهزة — Visuals

## 01 — توليد صورة بالكود (Diffusers)

```
python -c "from diffusers import AutoPipelineForText2Image
import torch
p=AutoPipelineForText2Image.from_pretrained('stabilityai/sdxl-turbo', torch_dtype=torch.float16, variant='fp16').to('cuda')
img=p(prompt='[وصف الصورة بالإنجليزي]', num_inference_steps=4, guidance_scale=0.0).images[0]
img.save('out.png')"
```
> اسم الموديل بيتغير حسب اللي نزّلته. الصور المولّدة بالموديلات ليها شروط استخدام خاصة بالموديل نفسه، فاقرأها قبل الاستخدام التجاري.

بواجهة أسهل: **ComfyUI** أو **InvokeAI** — تنصيب من صفحة المستودع، وتشتغل بالكتابة في الواجهة.

## 02 — شيل الخلفية

صورة واحدة (rembg):
```
rembg i input.png output.png
```

مجلد كامل (rembg):
```
rembg p input_folder output_folder
```

صورة أو فيديو (backgroundremover):
```
backgroundremover -i input.jpg -o output.png
backgroundremover -i input.mp4 -o output.mov
```

## 03 — تجهيز المقاسات (OpenCV)

قص وتغيير مقاس كل الصور في مجلد لمقاس 1080×1920 مع الحفاظ على النسبة:
```
python -c "import cv2, glob, os
os.makedirs('ready', exist_ok=True)
for f in glob.glob('images/*.jpg'):
    im=cv2.imread(f); h,w=im.shape[:2]; s=max(1080/w, 1920/h)
    im=cv2.resize(im,(int(w*s),int(h*s)))
    h2,w2=im.shape[:2]; x=(w2-1080)//2; y=(h2-1920)//2
    cv2.imwrite('ready/'+os.path.basename(f), im[y:y+1920, x:x+1080])"
```

تكبير صورة صغيرة بجودة (chaiNNer): افتح البرنامج → اسحب الصورة → اختار موديل التكبير → Run.

## 04 — صورة مصغّرة (Thumbnail)

مكوّنات الصورة المصغّرة اللي بتشتغل:
1. وش أو عنصر واحد كبير (ياخد نص الصورة).
2. نص 3–4 كلمات كبار، خط تقيل، أبيض بخلفية داكنة أو العكس.
3. تباين عالي، ألوان مش متقاربة.
4. مفيش تفاصيل صغيرة، لأنها بتضيع على الموبايل.

اعملها بـ OpenCV أو أي برنامج تصميم، المهم المقاس 1280×720.

# Video_Automation: المونتاج البرمجي والترجمة وإنتاج الفيديو

المجلد ده قلب الشغل: بنركّب الصوت والصورة، بنحرق الترجمة، وبنطلع الملف النهائي.

## الأدوات

### FFmpeg (رخصة LGPL-2.1+ أو GPL-2.0+ حسب طريقة البناء)
الأداة الأساسية لأي عملية فيديو، بتشتغل من سطر أوامر.
- لينك: https://github.com/FFmpeg/FFmpeg

### MoviePy (رخصة MIT)
مونتاج من كود بايثون: ترتيب المشاهد، تركيب الصوت، إضافة نص، تصدير.
- لينك: https://github.com/Zulko/moviepy

### LosslessCut (رخصة GPL-2.0)
برنامج بسيط لقص الفيديو بسرعة من غير إعادة ترميز، فالجودة بتفضل زي ما هي.
- لينك: https://github.com/mifi/lossless-cut

## وصفات FFmpeg جاهزة

### دمج فيديو مع تعليق صوتي
```
ffmpeg -i video.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4
```

### استخراج الصوت من فيديو (لتغذيته على Whisper)
```
ffmpeg -i video.mp4 -vn -ac 1 -ar 16000 audio.wav
```

### حرق الترجمة على الفيديو
```
ffmpeg -i video.mp4 -vf "subtitles=subtitles.srt:force_style='FontName=Arial,FontSize=22'" -c:a copy final.mp4
```

### تحويل الفيديو لمقاس عمودي ٩:١٦ مع قص المنتصف
```
ffmpeg -i video.mp4 -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920" -c:a copy vertical.mp4
```

### ضغط الفيديو لحجم أصغر
```
ffmpeg -i video.mp4 -c:v libx264 -crf 23 -preset medium -c:a aac -b:a 128k compressed.mp4
```

### تحويل صور متتالية لفيديو
```
ffmpeg -framerate 1 -i frame%03d.png -c:v libx264 -pix_fmt yuv420p -r 30 slides.mp4
```

### تجميع أكتر من فيديو في ملف واحد
اكتبي أسماء الملفات في `list.txt` بالشكل ده:
```
file 'part1.mp4'
file 'part2.mp4'
```
وبعدها:
```
ffmpeg -f concat -safe 0 -i list.txt -c copy merged.mp4
```

## مثال MoviePy: تركيب مشهد بصوت وترجمة

```python
from moviepy import VideoFileClip, AudioFileClip, TextClip, CompositeVideoClip

video = VideoFileClip("shot.mp4").subclipped(0, 6)
voice = AudioFileClip("voice.wav")
text = (TextClip(font="arial.ttf", text="الجفاف أسبابه كتير",
                 font_size=48, color="white", size=(1000, None), method="caption")
        .with_position(("center", 1500))
        .with_duration(video.duration))

final = CompositeVideoClip([video, text]).with_audio(voice)
final.write_videofile("final.mp4", fps=30, codec="libx264", audio_codec="aac")
```

## قواعد الشغل

1. بنبدأ بنسخة تجريبية بجودة منخفضة (٣٦٠p) ونتأكد من الشكل، وبعدها نعمل النسخة النهائية مرة واحدة، عشان نقلل الوقت والرصيد.
2. بنحفظ الملفات الخام والملفات النهائية في مجلدات منفصلة.
3. بنسمّي الملفات بأسماء واضحة: `project-name_shot-01_v1.mp4`.
4. مفيش إعادة ترميز من غير داعي، القص البسيط بيتعمل بـ `-c copy`.

## ملاحظات
- أوامر FFmpeg حساسة للترتيب، بننسخها من هنا زي ما هي وبنغيّر أسماء الملفات بس.
- الترجمة العربية محتاجة ملف بترميز UTF-8، وإلا الحروف بتظهر غلط.

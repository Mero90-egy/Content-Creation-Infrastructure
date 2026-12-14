# Audio: الصوت والتعليق الصوتي والتفريغ

المجلد ده بيغطي تلات حاجات: تحويل النص لكلام، تنضيف الصوت، وتفريغ الصوت لنص مع توقيت.

## ١. تحويل النص لكلام (TTS)

### Piper (رخصة GPL-3.0)
سريعة وخفيفة وبتشتغل على جهاز عادي، وفيها أصوات عربية.
- لينك: https://github.com/OHF-Voice/piper1-gpl
- أمر التشغيل:
```
piper -m ar_JO-kareem-medium.onnx -f voice.wav < script.txt
```
- ملاحظة: أسماء الأصوات المتاحة بتتغيّر، فبنتأكد من قائمة الأصوات في صفحة المستودع قبل التسجيل.

### Kokoro (رخصة Apache-2.0)
جودة صوت عالية جداً وحجم صغير، والأساس بتاعها إنجليزي.
- لينك: https://github.com/hexgrad/kokoro
- بتستخدميها إمتى: فيديو إنجليزي أو تجربة صوت نضيف.

### Chatterbox (رخصة MIT)
تحويل نص لكلام متعدد اللغات، وفيه نسخة بتقلّد نبرة صوت من تسجيل قصير.
- لينك: https://github.com/resemble-ai/chatterbox
- ملاحظة: نتأكد من قائمة اللغات المدعومة في صفحة المستودع قبل استخدام العربي.
- تنبيه: تقليد صوت شخص لازم يكون بموافقته، ومينفعش نستخدمه في أي حاجة مضللة.

## ٢. تفريغ الصوت لنص (Transcription)

### faster-whisper (رخصة MIT)
أسرع نسخة عملية من Whisper، وبتطلع توقيت لكل كلمة، وده اللي بيخلّي الترجمة مظبوطة.
- لينك: https://github.com/SYSTRAN/faster-whisper
- مثال بايثون:
```python
from faster_whisper import WhisperModel

model = WhisperModel("medium", device="cpu", compute_type="int8")
segments, info = model.transcribe("voice.wav", language="ar", word_timestamps=True)

for s in segments:
    print(s.start, s.end, s.text)
```

### whisper.cpp (رخصة MIT)
نفس الفكرة بس مكتوب بلغة C++ وبيشتغل على أي جهاز من غير مكتبات تقيلة.
- لينك: https://github.com/ggml-org/whisper.cpp
- أمر التشغيل:
```
./main -m models/ggml-medium.bin -f voice.wav -l ar -osrt -of subtitles
```
بيطلع ملف `subtitles.srt` جاهز.

### Whisper (رخصة MIT)
الأداة الأصلية من OpenAI، مرجع بنقارن بيه الجودة.
- لينك: https://github.com/openai/whisper

## ٣. تنضيف وتحسين الصوت

### DeepFilterNet (رخصة MIT / Apache-2.0)
بتشيل ضوضاء الخلفية (تكييف، شارع، مروحة) وبتخلي الصوت واضح.
- لينك: https://github.com/Rikorose/DeepFilterNet

### Demucs (رخصة MIT)
بتفصل الكلام عن الموسيقى أو الضوضاء في ملف واحد.
- لينك: https://github.com/facebookresearch/demucs
- ملاحظة: المستودع متوقف عن التحديث لكنه لسه شغال.

### FFmpeg لتوحيد مستوى الصوت
بيرفع الصوت الواطي وينزّل العالي لمستوى ثابت مناسب للسوشيال ميديا.
```
ffmpeg -i voice.wav -af loudnorm=I=-16:TP=-1.5:LRA=11 voice_clean.wav
```

## ترتيب الشغل المعتاد

1. تنضيف الصوت لو التسجيل فيه ضوضاء: DeepFilterNet أو FFmpeg.
2. تفريغ النص لو محتاجين ترجمة: faster-whisper أو whisper.cpp.
3. توليد التعليق الصوتي من السكريبت: Piper أو Chatterbox.
4. توحيد مستوى الصوت قبل المونتاج: FFmpeg loudnorm.

## ملاحظات
- كل الأدوات هنا بتشتغل على جهازك، فمفيش رصيد بيتصرف على التسجيل أو التفريغ.
- الموديلات الكبيرة بتدّي دقة أعلى بس بتبقى أبطأ. بنبدأ بالمتوسط وبنزوّد لو محتاجين.

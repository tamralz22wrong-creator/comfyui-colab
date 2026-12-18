# comfyui-colab

نوتبوك جاهز لتشغيل **ComfyUI** على Google Colab بكرت **T4 (16 جيجا)** — وشوش بشرية واقعية وفيديو منها، من غير كارت قوي على جهازك.

A ready-to-run Google Colab notebook that installs ComfyUI on a free T4 GPU with a faces-first pipeline: realistic portrait → face detailer → image-to-video (WAN 2.1 VACE) → 1080p upscale, and prints a public link you open in any browser.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tamralz22wrong-creator/comfyui-colab/blob/main/ComfyUI_Colab_T4.ipynb)

## المسار

1. **صورة وش** واقعية بـRealVisXL V5 + **FaceDetailer** (Impact Pack) يظبط الوش.
2. نفس الصورة تتحول **فيديو** بـ**WAN 2.1 VACE 1.3B** (image/reference to video).
3. **upscale لـ1920×1080** بخلية جاهزة (Real-ESRGAN x2 + ffmpeg).

الثبات: نفس الصورة المرجعية = نفس الوش في كل المشاهد. InstantID اختياري لتوليد نفس الوش بزوايا مختلفة.

## المحتويات

| الملف | إيه ده |
|---|---|
| `ComfyUI_Colab_T4.ipynb` | النوتبوك: تثبيت + موديلات + workflows + نفق عام + upscale |
| `workflows/face_detailer_realvisxl.json` | صورة بورتريه + FaceDetailer (RealVisXL V5، 832×1216) |
| `workflows/wan21_t2v_1.3b_t4.json` | نص → فيديو WAN 2.1 1.3B مضبوط على T4 |

## طريقة التشغيل

1. افتح اللينك فوق.
2. **Runtime → Change runtime type → T4 GPU → Save**.
3. **Runtime → Run all**.
4. استنى لحد ما آخر خلية تطبع لينك `https://....trycloudflare.com` — افتحه في تاب جديد.

أول تشغيل: 10–20 دقيقة (تثبيت + تنزيل ~20 جيجا موديلات).

## الموديلات

| الموديل | الاستخدام | الحجم | المصدر |
|---|---|---|---|
| RealVisXL V5.0 (fp16) | صور واقعية للوشوش | ~6.5 GB | `SG161222/RealVisXL_V5.0` |
| WAN 2.1 VACE 1.3B (fp16) | صورة → فيديو | ~2.8 GB | `Comfy-Org/Wan_2.1_ComfyUI_repackaged` |
| WAN 2.1 T2V 1.3B (fp16) | نص → فيديو | ~2.8 GB | نفس المصدر |
| umt5-xxl (fp8) | الـtext encoder بتاع WAN | ~6.7 GB | نفس المصدر |
| WAN 2.1 VAE | فك ترميز الفيديو | ~0.25 GB | نفس المصدر |
| face_yolov8m + SAM vit_b | كشف وتقطيع الوش (FaceDetailer) | ~0.4 GB | `Bingsu/adetailer` + Meta SAM |
| Real-ESRGAN x2 | upscale لـ1080p | ~64 MB | `ai-forever/Real-ESRGAN` |

في النوتبوك متغيّرات في أول خلية موديلات: `IMAGE_MODEL` و`VIDEO_MODEL` و`TEXT_TO_VIDEO` و`FACE_DETAILER` و`INSTANTID`.

## حدود لازم تعرفها

- **الجلسة مؤقتة.** كولاب المجاني بيقطع الجلسة بعد فترة خمول (~90 دقيقة) أو ~12 ساعة، وممكن تسقط فجأة. كل حاجة في `/content` بتضيع. شغّل خلية **حفظ الشغل** قبل ما تقفل ونزّل الـZIP من لوحة Files.
- **سياسة جوجل:** كولاب بيمنع على الحسابات المجانية (من غير رصيد compute units) الاستخدام اللي بيتجاوز واجهة النوتبوك لصالح واجهة ويب، وده بيشمل واجهات توليد المحتوى — الجلسة ممكن تتقفل من غير إنذار. Colab Pro أو الدفع حسب الاستخدام بيرفع القيد.
- **اللينك العام مفتوح:** أي حد معاه اللينك يقدر يستخدم ComfyUI بتاعك. متشاركوش.
- **السرعة على T4:** صورة بورتريه بـFaceDetailer ≈ 1–2 دقيقة. فيديو 33 فريم 832×480 بـVACE ≈ 10–18 دقيقة. upscale لـ1080p ≈ 1–3 دقايق لـ33 فريم.
- **الوش الثابت:** بيتحقق من نفس الصورة المرجعية. InstantID بيوسّع الخيارات لكن تركيبه (insightface) مش مضمون على كولاب.

## الترخيص

الكود هنا حر الاستخدام. الموديلات ليها تراخيصها: WAN 2.1 بـ Apache-2.0، وRealVisXL وSDXL-Turbo وReal-ESRGAN لكل واحد ترخيصه على صفحته في Hugging Face — راجعها قبل أي استخدام تجاري.

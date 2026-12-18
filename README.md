# comfyui-colab

نوتبوك جاهز لتشغيل **ComfyUI** على Google Colab بكرت **T4 (16 جيجا)** — توليد صور وفيديو من المتصفح، من غير كارت قوي على جهازك.

A ready-to-run Google Colab notebook that installs ComfyUI on a free T4 GPU, downloads a fast image model and a small video model, and prints a public link you open in any browser.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tamralz22wrong-creator/comfyui-colab/blob/main/ComfyUI_Colab_T4.ipynb)

## المحتويات

| الملف | إيه ده |
|---|---|
| `ComfyUI_Colab_T4.ipynb` | النوتبوك: تثبيت + موديلات + نفق عام |
| `workflows/wan21_t2v_1.3b_t4.json` | workflow فيديو جاهز مضبوط على T4 (WAN 2.1 T2V 1.3B) |

## طريقة التشغيل

1. افتح اللينك فوق.
2. **Runtime → Change runtime type → T4 GPU → Save**.
3. **Runtime → Run all**.
4. استنى لحد ما آخر خلية تطبع لينك `https://....trycloudflare.com` — افتحه في تاب جديد.

أول تشغيل: 5–15 دقيقة (تثبيت + تنزيل ~17 جيجا موديلات).

## الموديلات اللي بينزّلها

| الموديل | الاستخدام | الحجم | المصدر |
|---|---|---|---|
| SDXL-Turbo (fp16) | صور سريعة (1–4 خطوات) | ~6.9 GB | `stabilityai/sdxl-turbo` |
| WAN 2.1 T2V 1.3B (fp16) | فيديو نص → فيديو، 480p | ~2.8 GB | `Comfy-Org/Wan_2.1_ComfyUI_repackaged` |
| umt5-xxl (fp8) | الـtext encoder بتاع WAN | ~6.7 GB | نفس المصدر |
| WAN 2.1 VAE | فك ترميز الفيديو | ~0.25 GB | نفس المصدر |

في النوتبوك متغيّرين في أول خلية موديلات لو عايز تغيّرهم: `IMAGE_MODEL` (فيه كمان `sd15` و`none`) و `VIDEO_MODEL`.

## حدود لازم تعرفها

- **الجلسة مؤقتة.** كولاب المجاني بيقطع الجلسة بعد فترة خمول (~90 دقيقة) أو ~12 ساعة، وممكن تسقط فجأة. كل حاجة في `/content` بتضيع: الموديلات، الصور، الفيديوهات. شغّل خلية **حفظ الشغل** قبل ما تقفل ونزّل الـZIP من لوحة Files.
- **سياسة جوجل:** كولاب بيمنع على الحسابات المجانية (من غير رصيد compute units) الاستخدام اللي بيتجاوز واجهة النوتبوك لصالح واجهة ويب، وده بيشمل واجهات توليد المحتوى — الجلسة ممكن تتقفل من غير إنذار. Colab Pro أو الدفع حسب الاستخدام بيرفع القيد.
- **اللينك العام مفتوح:** أي حد معاه اللينك يقدر يستخدم ComfyUI بتاعك. متشاركوش.
- **السرعة:** فيديو 33 فريم 832×480 بـ20 خطوة على T4 بياخد تقريباً 8–15 دقيقة. الصور بثواني.

## الترخيص

الكود هنا حر الاستخدام. الموديلات ليها تراخيصها: WAN 2.1 بـ Apache-2.0، و**SDXL-Turbo بترخيص Stability AI Community (غير تجاري)** — لو هتستخدم الصور تجارياً استبدل الموديل بواحد مرخّص للاستخدام التجاري.

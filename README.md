# استوديو صحة أقراص SMART وNVMe | SMART & NVMe Drive Health Studio

**المبرمج مرتضى / Programmer Mortada**

🔗 المعاينة الحية | Live preview: https://murtaza-omr.github.io/smart-drive-health-studio/

## العربية

أداة حقيقية بالكامل تعمل في المتصفح: الصق مخرجات `smartctl` الحقيقية لقرص HDD أو SSD أو NVMe (نص `smartctl -a` أو JSON بـ `smartctl -j -a`) فيُحلَّل محلياً 100٪ دون أن تغادر بيانات قرصك جهازك:

- **درجة صحة من 100 بخصومات معلنة سطراً بسطر** — لا أرقام زينة ولا نتائج مكتوبة سلفاً.
- تنبيهات حرجة: قطاعات مُعاد تخصيصها (5) / معلّقة (197) / غير قابلة للتصحيح (198)، تآكل NVMe (Percentage Used)، احتياطي NVMe منخفض، أخطاء وسائط، حرارة، عمر تشغيلي، أخطاء CRC (كابل غالباً) — كل تنبيه مع توصية عملية.
- **لوحة تحكم بارزة**: عدد الأقراص، أسوأ درجة، التنبيهات الحرجة، متوسط الحرارة، السعة الكلية، ساعات التشغيل + رسم متحرك لدرجة كل قرص + سجل أحداث.
- مقارنة أقراص مرتّبة من الأسوأ صحة، وجدول سمات SMART كاملاً كما ورد من القرص.
- **لقطات تاريخية** على جهازك تكشف تدهور القرص عبر الزمن (نمو القطاعات/التآكل بين لقطتين).
- تصدير JSON/CSV وطباعة تقرير، ومساعدة «صابونة AI» داخل المشروع تجيب عن أقراصك من بياناتها الحقيقية.
- ثنائي اللغة عربي RTL / إنجليزي LTR بالكامل.

### طريقة الاستخدام خطوة بخطوة
1. ثبّت `smartmontools` على جهازك.
2. شغّل: لينكس `sudo smartctl -a /dev/sda` أو `sudo smartctl -a /dev/nvme0` · ويندوز كمسؤول `smartctl -a C:` · ماك `sudo smartctl -a /dev/disk0` (أو أضف `-j` لصيغة JSON).
3. انسخ المخرجات كاملة والصقها في صندوق الإدخال، أو ارفع ملف `.txt`/`.json`.
4. اضغط «تحليل القرص» واقرأ الدرجة والخصومات والتوصيات في بطاقة القرص ولوحة التحكم.
5. كرّر لأقراصك الأخرى للمقارنة، واحفظ «لقطة تاريخية» لتتبّع التدهور لاحقاً.
6. أي تنبيه حرج = انسخ بياناتك احتياطياً الآن. الدرجة إرشاد من بيانات القرص نفسه وليست تنبؤاً مضموناً بالعطل.

## English

A fully real in-browser tool: paste your HDD/SSD/NVMe drive's real `smartctl` output (text `smartctl -a` or JSON `smartctl -j -a`) and it is analyzed 100% locally — your drive data never leaves your device:

- **Health score out of 100 with every deduction disclosed line by line** — no decorative numbers, no pre-written results.
- Critical alerts: reallocated (5) / pending (197) / uncorrectable (198) sectors, NVMe wear (Percentage Used), low NVMe spare, media errors, temperature, operating age, CRC errors (usually the cable) — each with a practical recommendation.
- **Prominent dashboard**: drive count, worst score, critical alerts, average temperature, total capacity, power-on hours + animated per-drive chart + event log.
- Drive comparison sorted worst-first, and the full SMART attribute table exactly as the drive reported it.
- **Historical snapshots** on your device expose degradation over time (sector/wear growth between snapshots).
- JSON/CSV export, printable report, and the in-project **Sabouna AI** assistant answering about your drives from their real data.
- Fully bilingual Arabic RTL / English LTR.

### How to use, step by step
1. Install `smartmontools` on your machine.
2. Run: Linux `sudo smartctl -a /dev/sda` or `sudo smartctl -a /dev/nvme0` · Windows (admin) `smartctl -a C:` · macOS `sudo smartctl -a /dev/disk0` (add `-j` for JSON).
3. Copy the full output and paste it into the input box, or upload a `.txt`/`.json` file.
4. Press “Analyze drive” and read the score, deductions and recommendations on the drive card and dashboard.
5. Repeat for your other drives to compare them, and save a “historical snapshot” to track degradation later.
6. Any critical alert = back up now. The score is guidance from the drive's own data, not a guaranteed failure prediction.

## تواصل | Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**

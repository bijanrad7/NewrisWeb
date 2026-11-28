# # NEURIS Classification Model — Overview

[English](#english) | [فارسی](#فارسی)

---

<a id="english"></a>

## English

### What it is

The NEURIS classification model is an AI model that looks at a brain MRI image and tells you which of four categories it belongs to. It is designed to support radiology workflows by giving a fast, consistent first reading of each scan.

### Input

- One brain MRI slice as a standard image file (JPG or PNG).
- Images are automatically converted to grayscale and resized to 256 × 256, so no manual preparation is needed.

### Output

The model returns a probability for each of four classes, adding up to 100 %:

| Class | Meaning |
|---|---|
| `glioma` | Glioma tumor |
| `meningioma` | Meningioma tumor |
| `pituitary` | Pituitary tumor |
| `no_tumor` | No tumor detected |

The class with the highest probability is the model's prediction, and its probability serves as a confidence score.

### Accuracy

Measured on **889 unseen MRI images** that were never used in training or model selection:

| Metric | Result |
|---|---:|
| **Overall accuracy (held-out test set)** | **93.25 %** |

Supporting results on a separate validation set of 892 images:

| Metric | Result |
|---|---:|
| Accuracy | 92.71 % |
| Macro F1-score | 0.926 |
| Macro ROC-AUC | 0.992 |

| Class | Precision | Recall |
|---|---:|---:|
| glioma | 94.4 % | 92.4 % |
| meningioma | 89.5 % | 88.3 % |
| pituitary | 95.1 % | 96.0 % |
| no_tumor | 89.7 % | 95.8 % |

In plain terms: on new scans, the model gives the correct category for about **93 out of every 100 images**.

### Speed

Roughly 26 ms per image on a standard CPU, with no GPU required.

### Important notice

These results come from an internal, retrospective evaluation on a single dataset. They are **not** clinical validation. The model is a research prototype and must not be used for diagnosis or patient-care decisions. Clinical use would require external multi-centre validation and regulatory review.

---

<a id="فارسی"></a>

<div dir="rtl">

## فارسی

### این مدل چیست؟

مدل طبقه‌بندی NEURIS یک مدل هوش مصنوعی است که تصویر MRI مغز را بررسی می‌کند و مشخص می‌کند که تصویر در کدام یک از چهار دسته قرار می‌گیرد. هدف آن پشتیبانی از روند کار رادیولوژی با ارائه‌ی یک قرائت اولیه‌ی سریع و یکنواخت از هر اسکن است.

### ورودی

- یک برش MRI مغز به‌صورت فایل تصویر استاندارد (JPG یا PNG).
- تصویر به‌طور خودکار به خاکستری تبدیل و به اندازه‌ی ۲۵۶ × ۲۵۶ تغییر اندازه می‌یابد، پس آماده‌سازی دستی لازم نیست.

### خروجی

مدل برای هر یک از چهار کلاس یک احتمال برمی‌گرداند که مجموع آن‌ها ۱۰۰٪ است:

| کلاس | معنی |
|---|---|
| `glioma` | تومور گلیوما |
| `meningioma` | تومور منینژیوما |
| `pituitary` | تومور هیپوفیز |
| `no_tumor` | بدون تومور |

کلاسی که بیشترین احتمال را دارد پیش‌بینی مدل است و احتمال آن به‌عنوان امتیاز اطمینان استفاده می‌شود.

### دقت

اندازه‌گیری روی **۸۸۹ تصویر MRI دیده‌نشده** که هرگز در آموزش یا انتخاب مدل استفاده نشده‌اند:

| معیار | نتیجه |
|---|---:|
| **دقت کلی (داده‌ی تست)** | **۹۳٫۲۵٪** |

نتایج تکمیلی روی یک مجموعه‌ی اعتبارسنجی جداگانه با ۸۹۲ تصویر:

| معیار | نتیجه |
|---|---:|
| دقت | ۹۲٫۷۱٪ |
| Macro F1 | ۰٫۹۲۶ |
| Macro ROC-AUC | ۰٫۹۹۲ |

| کلاس | Precision | Recall |
|---|---:|---:|
| glioma | ۹۴٫۴٪ | ۹۲٫۴٪ |
| meningioma | ۸۹٫۵٪ | ۸۸٫۳٪ |
| pituitary | ۹۵٫۱٪ | ۹۶٫۰٪ |
| no_tumor | ۸۹٫۷٪ | ۹۵٫۸٪ |

به زبان ساده: روی اسکن‌های جدید، مدل حدود **۹۳ تصویر از هر ۱۰۰ تصویر** را در دسته‌ی درست قرار می‌دهد.

### سرعت

حدود ۲۶ میلی‌ثانیه برای هر تصویر روی CPU معمولی، بدون نیاز به GPU.

### نکته‌ی مهم

این نتایج حاصل ارزیابی داخلی و گذشته‌نگر روی یک دیتاست هستند و **اعتبارسنجی بالینی نیستند**. مدل یک نمونه‌ی اولیه‌ی تحقیقاتی است و نباید برای تشخیص یا تصمیم‌گیری درمانی استفاده شود. استفاده‌ی بالینی نیازمند اعتبارسنجی خارجی چندمرکزی و بررسی نظارتی است.

</div>

# 🖼️ Image Storage & Usage Guide (Django + React)

---

# 🎯 PURPOSE

This document explains:

* Where images are stored
* How images are saved in database
* How frontend displays images
* How to add new images correctly

---

# 📂 STEP 1: IMAGE STORAGE LOCATION

All product images are stored inside:

```bash
backend/media/products/
```

---

## 📁 Example Structure

```text
backend/
 ├── media/
      ├── products/
           ├── mccb.webp
           ├── acb.webp
           ├── plc.webp
```

👉 This is the **actual physical storage**

---

# 🧠 STEP 2: HOW IMAGE IS SAVED IN DATABASE

In Django database, only the **path is saved**, not full URL.

### Example:

```text
products/mccb.webp
```

---

## ❗ Important

| Correct            | Wrong                       |
| ------------------ | --------------------------- |
| products/mccb.webp | /media/products/mccb.webp ❌ |
| products/acb.webp  | C:/images/acb.webp ❌        |

---

# ⚙️ STEP 3: DJANGO CONFIGURATION

---

## settings.py

```python
MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
```

---

## urls.py

```python
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    path('api/', include('products.urls')),
] + static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

---

# 🌐 STEP 4: IMAGE URL GENERATED

Django converts stored path into URL:

```text
products/mccb.webp
        ↓
http://127.0.0.1:8000/media/products/mccb.webp
```

---

# ⚛️ STEP 5: FRONTEND (REACT)

In React, images are displayed using:

```javascript
image: item.image
  ? "http://127.0.0.1:8000" + item.image
  : "http://127.0.0.1:8000/media/products/product.jpg"
```

---

## ✅ Final Output

```text
http://127.0.0.1:8000/media/products/mccb.webp
```

---

# 🔄 COMPLETE FLOW

```text
Image file → media/products/
        ↓
Saved in DB → products/mccb.webp
        ↓
API → /media/products/mccb.webp
        ↓
React → displays image
```

---

# 🪜 STEP 6: HOW TO ADD NEW IMAGE

---

## ✅ Step 1: Copy Image

Place image in:

```bash
backend/media/products/
```

---

## ✅ Step 2: Add in Excel

```text
products/mccb.webp
```

---

## ✅ Step 3: Import API

```bash
http://127.0.0.1:8000/api/import/
```

---

## ✅ Step 4: Refresh Frontend

👉 Image will show automatically

---

# 🧪 STEP 7: TEST IMAGE

Open in browser:

```text
http://127.0.0.1:8000/media/products/mccb.webp
```

---

## RESULT

| Output      | Meaning      |
| ----------- | ------------ |
| Image loads | ✅ Correct    |
| 404 error   | ❌ Wrong path |

---

# 🚨 COMMON ERRORS

---

## ❌ Image not showing

✔ File not in folder
✔ Wrong file name
✔ Excel path mismatch

---

## ❌ 404 Error

✔ Check media/products folder
✔ Check spelling
✔ Check extension (.webp/.jpg)

---

## ❌ Wrong path in Excel

```text
/media/products/mccb.webp ❌
```

---

# 🧠 IMPORTANT RULES

---

✔ Always store images in `media/products/`
✔ Use same file name in Excel
✔ Do NOT use full path
✔ Django handles `/media/` automatically

---

# 🎯 FINAL UNDERSTANDING

```text
Image → media folder → DB path → API → React → UI
```

---

# 🚀 STATUS

✅ Image system working
✅ Dynamic loading
✅ No code change needed for new images

---

# 📌 NOTE

For future improvements:

* Admin panel upload
* Multiple images per product
* Image zoom feature

---

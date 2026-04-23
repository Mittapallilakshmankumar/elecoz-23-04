# 🛒 Complete Product Management Guide (Django + React)

---

# 🎯 PROJECT OVERVIEW

This project is a **full-stack product listing system**:

* Backend: Django (API + Media storage)
* Frontend: React (UI + Filters + Search)

---

# 🧠 SYSTEM FLOW (IMPORTANT)

```text
Excel → Django Import API → Database → API → React → UI
```

---

# 🔥 PART 1: BACKEND SETUP

---

## ✅ Step 1: Media Folder Setup

📂 Path:

```bash
backend/media/products/
```

👉 This folder stores product images

### Example:

```text
products/
 ├── mccb.webp
 ├── acb.webp
 ├── plc.webp
```

---

## ✅ Step 2: settings.py Configuration

Make sure this exists:

```python
MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
```

---

## ✅ Step 3: urls.py Configuration

```python
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    path('api/', include('products.urls')),
] + static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

---

# 🔥 PART 2: PRODUCT DATA (EXCEL)

---

## ✅ Step 4: Excel Format

Your Excel must have:

```text
name
code
price
old_price
discount
ampere
poles
breaking_capacity
setting_type
category
brand
image1
image2
```

---

## 🖼️ IMPORTANT (IMAGES)

👉 Write ONLY:

```text
products/mccb.webp
```

❌ Wrong:

```text
/media/products/mccb.webp
C:/images/mccb.webp
```

---

# 🔥 PART 3: IMPORT PRODUCTS

---

## ✅ Step 5: Import API

Call:

```bash
http://127.0.0.1:8000/api/import/
```

---

## ✅ Step 6: Verify API

Open:

```bash
http://127.0.0.1:8000/api/products/
```

---

### You must see:

```json
{
  "name": "MCCB",
  "image": "/media/products/mccb.webp",
  "category_slug": "mccb"
}
```

---

# 🔥 PART 4: FRONTEND (REACT)

---

## ✅ Step 7: Fetch Data

```js
useEffect(() => {
  fetch("http://127.0.0.1:8000/api/products/")
    .then(res => res.json())
    .then(data => setApiProducts(data));
}, []);
```

---

## ✅ Step 8: Image Rendering

```js
image: item.image
  ? "http://127.0.0.1:8000" + item.image
  : "http://127.0.0.1:8000/media/products/product.jpg"
```

---

# 🔥 PART 5: FILTER SYSTEM

---

## ✅ Step 9: Filter Logic

```js
const productsList = useMemo(() => {
  let filtered = apiProducts;

  if (Object.keys(selectedFilters).length === 0) {
    return filtered;
  }

  return filtered.filter((item) => {
    return Object.entries(selectedFilters).every(([key, values]) => {
      return values.some((v) =>
        item.selectors?.some((s) =>
          s.toLowerCase().includes(v.toLowerCase())
        )
      );
    });
  });
}, [apiProducts, selectedFilters]);
```

---

## 🧠 IMPORTANT RULE

❌ Do NOT call API for filters
✅ Always filter in React

---

# 🔥 PART 6: SEARCH SYSTEM

---

## ✅ Step 10: Navbar Search

```js
navigate(`/products?search=${value}`);
```

---

## ✅ Step 11: Read in Product Page

```js
const [searchParams] = useSearchParams();
const searchText = searchParams.get("search") || "";
```

---

## ✅ Step 12: Apply Search Filter

```js
if (searchText.trim() !== "") {
  filtered = filtered.filter((item) =>
    item.title.toLowerCase().includes(searchText.toLowerCase())
  );
}
```

---

# 🔥 PART 7: CATEGORY SYSTEM

---

## ✅ Step 13: Backend must send:

```json
category_slug: "mccb"
```

---

## ✅ Step 14: Frontend filter

```js
item.categorySlug === "mccb"
```

---

# 🔥 PART 8: ADD NEW PRODUCT (REAL WORKFLOW)

---

## 🪜 Steps:

1. Add image → `media/products/`
2. Add row in Excel
3. Call import API
4. Refresh frontend
5. Product appears automatically

---

# 🚨 COMMON ERRORS

---

## ❌ Image not loading

✔ Check file name
✔ Check media folder
✔ Check Excel path

---

## ❌ Filters not working

✔ Remove API calls
✔ Use React filter

---

## ❌ Search not working

✔ Use `useSearchParams`
✔ Remove useState search

---

## ❌ No products showing

✔ Check API data
✔ Check mapping

---

# 🚀 FUTURE IMPROVEMENTS

---

## 🔹 Level 2

* Admin panel upload
* Multiple images
* Product detail page improvements

---

## 🔹 Level 3

* Cart backend sync
* Wishlist database
* User authentication

---

## 🔹 Level 4 (Production)

* Pagination API
* Search API
* Caching
* Deployment (AWS / Vercel)

---

# 🎉 FINAL UNDERSTANDING

---

```text
Backend = Data + Images
Frontend = UI + Filters + Search
```

---

# 🧠 GOLDEN RULE

```text
Add product → No code change
Everything should be dynamic
```

---

# 🚀 STATUS

✅ Full system working
✅ Scalable
✅ Ready for company use

---

# 👨‍💻 AUTHOR NOTE

Follow this guide step-by-step to avoid bugs and save time.

---


############
🎯 YOUR QUESTION

👉 “Where images are stored?”
👉 “How they are stored?”
👉 “How frontend gets them?”

🧠 SIMPLE ANSWER
Images are stored in:
👉 backend/media/products/
📂 STEP 1: WHERE IMAGE IS STORED

👉 In your project:

backend/
 ├── media/
      ├── products/
           ├── mccb.webp
           ├── acb.webp
           ├── plc.webp

👉 This is the actual storage location

🧠 STEP 2: HOW IMAGE PATH IS SAVED

In database (Django):

products/mccb.webp

👉 NOT full path
👉 Only relative path

🔥 STEP 3: HOW DJANGO SERVES IMAGE

In settings.py:

MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')

In urls.py:

+ static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)

👉 So Django creates URL:

http://127.0.0.1:8000/media/products/mccb.webp
🌐 STEP 4: HOW FRONTEND USES IMAGE

In React:

image: "http://127.0.0.1:8000" + item.image

👉 Final image URL:

http://127.0.0.1:8000/media/products/mccb.webp
🔄 COMPLETE FLOW
Image file → media/products/
        ↓
Saved in DB → products/mccb.webp
        ↓
API → /media/products/mccb.webp
        ↓
React → displays image
🚨 IMPORTANT RULES
✅ Rule 1: Image must exist
media/products/mccb.webp
✅ Rule 2: Excel must match name
products/mccb.webp
❌ Wrong:
products/mccb.png   ❌
products/mccb1.webp ❌
✅ Rule 3: No full path
❌ C:/images/mccb.webp
❌ /media/products/mccb.webp
🧪 TEST YOUR IMAGE

👉 Open browser:

http://127.0.0.1:8000/media/products/mccb.webp
✅ If image shows → correct
❌ If 404 → wrong path
🎯 FINAL UNDERSTANDING
Step	What happens
1	Image stored in media folder
2	Path saved in DB
3	Django serves via /media/
4	React displays image

🧠 GOLDEN LINE
Image file → media → DB path → API → React
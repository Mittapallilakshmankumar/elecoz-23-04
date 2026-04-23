# 🛒 How to Add New Products (Real Workflow Guide)

---

# 🎯 PURPOSE

This guide explains:

* Where to collect product data
* How to create categories
* How to add products properly
* What format to follow

---

# 🧠 REAL-WORLD FLOW

```text id="flow1"
Company → Product Data → Excel → Backend → Frontend
```

---

# 🔥 STEP 1: COLLECT PRODUCT DATA

👉 You will receive product details from:

### 📌 Sources:

```text id="flow2"
- Company catalog (PDF / Excel)
- Manufacturer website (Siemens, ABB, etc.)
- Internal data team
- Manual entry
```

---

## 📋 REQUIRED DETAILS

For each product, collect:

```text id="flow3"
- Product Name
- Code
- Price
- Old Price
- Discount
- Ampere
- Poles
- Breaking Capacity
- Setting Type
- Category
- Brand
- Images
```

---

# 🔥 STEP 2: CATEGORY DECISION

👉 Before adding product, check:

## ❓ Category already exists?

### ✅ YES → Use existing

```text id="flow4"
MCCB / ACB / PLC
```

### ❌ NO → Create new category

Example:

```text id="flow5"
MCB
Transformer
Switchgear
```

---

# 🔥 STEP 3: ADD CATEGORY (BACKEND)

👉 Option 1: Django Admin

```bash id="flow6"
http://127.0.0.1:8000/admin/
```

👉 Add Category:

```text id="flow7"
Name: MCB
```

---

👉 Option 2: Automatically via Excel import
(If your import code supports it)

---

# 🔥 STEP 4: ADD IMAGES

👉 Save images in:

```bash id="flow8"
backend/media/products/
```

---

## 🖼️ Naming Rule

```text id="flow9"
mcb1.webp
mcb2.webp
abb_mccb.webp
```

---

# 🔥 STEP 5: UPDATE EXCEL FILE

👉 Add new row:

```text id="flow10"
name: ABB MCB 100A
code: ABB100
price: 1200
category: MCB
brand: ABB
image1: products/mcb1.webp
```

---

## ❗ IMPORTANT

✔ Image path must match file name
✔ Category must match exactly

---

# 🔥 STEP 6: IMPORT PRODUCTS

Call API:

```bash id="flow11"
http://127.0.0.1:8000/api/import/
```

---

# 🔥 STEP 7: VERIFY BACKEND

Open:

```bash id="flow12"
http://127.0.0.1:8000/api/products/
```

---

Check:

```text id="flow13"
- Product visible
- Category correct
- Image path correct
```

---

# 🔥 STEP 8: FRONTEND CHECK

👉 Refresh React app

```bash id="flow14"
npm run dev
```

---

👉 Verify:

```text id="flow15"
✔ Product visible
✔ Image showing
✔ Filter working
✔ Search working
```

---

# 🧠 HOW CATEGORY WORKS

---

## Backend:

```text id="flow16"
category = "MCCB"
category_slug = "mccb"
```

---

## Frontend:

```text id="flow17"
Filters use category_slug
```

---

# 🚨 COMMON MISTAKES

---

## ❌ Category mismatch

```text id="flow18"
MCCB vs mccb vs McCb ❌
```

✔ Always consistent

---

## ❌ Image not found

```text id="flow19"
Wrong file name
Wrong extension
```

---

## ❌ Excel mistake

```text id="flow20"
products/mccb.png (file is .webp)
```

---

# 🎯 FINAL WORKFLOW

```text id="flow21"
1. Collect product data
2. Add category (if needed)
3. Save image in media/products
4. Add row in Excel
5. Call import API
6. Check API
7. Refresh frontend
```

---

# 🚀 SYSTEM BEHAVIOR

```text id="flow22"
No need to change code
Everything dynamic
```

---

# 🎉 FINAL SUMMARY

```text id="flow23"
Category → backend
Product → Excel
Image → media folder
Import → API
Display → React
```

---

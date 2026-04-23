# 📘 B2B Conversion Feature – Complete Guide

## 🎯 Overview

This feature allows a user to:

1. Apply for B2B account
2. Save data in backend (Django)
3. Admin approves request
4. Frontend updates automatically (B2C → B2B)

---

# 🧩 FLOW

```
User → Fill Form → Submit → Save in DB → Admin Approves → UI Updates
```

---

# 🖥️ FRONTEND (React)

## ✅ Step 1: Add State

```js
import { useState, useEffect } from "react";

const [b2bStatus, setB2bStatus] = useState("");
```

---

## ✅ Step 2: Fetch Status

```js
useEffect(() => {
  const user = JSON.parse(localStorage.getItem("loggedInUser"));

  if (user?.id) {
    fetch(`http://127.0.0.1:8000/api/b2b-status/?user_id=${user.id}`)
      .then(res => res.json())
      .then(data => {
        console.log("STATUS:", data);
        setB2bStatus(data.status);
      });
  }
}, []);
```

---

## ✅ Step 3: Show Status Message

👉 Place this **above form (below "Business Information")**

```js
{b2bStatus === "approved" && (
  <p className="text-green-600 font-semibold mt-3">
    You are already a B2B user ✅
  </p>
)}

{b2bStatus === "pending" && (
  <p className="text-yellow-600 mt-3">
    Your request is under review ⏳
  </p>
)}
```

---

## ✅ Step 4: Disable Button

```js
<button
  onClick={handleSubmit}
  disabled={b2bStatus === "approved" || b2bStatus === "pending"}
>
  Convert to B2B Account
</button>
```

---

## ✅ Step 5: Send Data to Backend

```js
const handleSubmit = async () => {
  const user = JSON.parse(localStorage.getItem("loggedInUser"));

  const res = await fetch("http://127.0.0.1:8000/api/b2b/", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      ...formData,
      user_id: user?.id,
    }),
  });
};
```

---

# 🖥️ BACKEND (Django)

## ✅ Step 1: B2B Request API

```python
@api_view(['POST'])
def b2b_request(request):

    user_id = request.data.get("user_id")
    user = User.objects.filter(id=user_id).first()

    B2BRequest.objects.create(
        user=user,
        company_name=request.data.get("companyName"),
        gst_number=request.data.get("gst"),
        industry=request.data.get("industry"),
    )

    return Response({"message": "B2B request submitted"})
```

---

## ✅ Step 2: Get Status API

```python
@api_view(['GET'])
def get_b2b_status(request):
    user_id = request.GET.get("user_id")

    b2b = B2BRequest.objects.filter(user_id=user_id).first()

    if b2b:
        return Response({"status": b2b.status})
    else:
        return Response({"status": "not_applied"})
```

---

## ✅ Step 3: URLs

```python
urlpatterns = [
    path('b2b/', b2b_request),
    path('b2b-status/', get_b2b_status),
]
```

---

# 🧑‍💼 ADMIN SIDE

## 👉 Where to approve?

1. Open:

```
http://127.0.0.1:8000/admin/
```

2. Go to:

```
B2B Requests
```

3. Click user record

4. Change:

```
status = approved
```

5. Click Save

---

# 🎯 FINAL RESULT

| Status      | UI Output            |
| ----------- | -------------------- |
| not_applied | Show form            |
| pending     | "Under review ⏳"     |
| approved    | "Already B2B user ✅" |

---

# 🚀 YOU COMPLETED

✔ Full-stack feature
✔ API integration
✔ Admin workflow
✔ Dynamic UI

---

# 📌 NEXT (Recommended)

* JWT Authentication 🔐
* Email notification 📧
* Admin dashboard UI 📊

---

**You are now building real-world production features 👍**

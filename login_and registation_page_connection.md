# 🔐 Login & Register Fix Guide (React + Django)

This guide explains all fixes we did so you can reuse them anytime.

---

# ✅ 1. LOGIN PAGE FIX (React)

## ❌ Problem

* API not calling
* Wrong function structure

## ✅ Fix

```js
const handleSignIn = () => {
  const email = formData.email.trim();
  const password = formData.password;

  if (!email || !password) {
    setError("Enter your email and password");
    return;
  }

  fetch("http://127.0.0.1:8000/api/login/", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({ email, password }),
  })
    .then((res) => res.json())
    .then((data) => {
      if (data.error) {
        setError(data.error);
      } else {
        localStorage.setItem("loggedInUser", JSON.stringify(data.user));
        navigate("/", { replace: true });
      }
    })
    .catch(() => setError("Something went wrong"));
};
```

---

# ✅ 2. SAVE LOGIN DATA

```js
localStorage.setItem("loggedInUser", JSON.stringify(data.user));
```

👉 This is very important for login persistence

---

# ✅ 3. AUTO REDIRECT AFTER LOGIN

```js
navigate("/", { replace: true });
```

👉 Always go to home page after login

---

# ✅ 4. useEffect FIX (IMPORTANT)

## ❌ Wrong

Outside component

## ✅ Correct

```js
useEffect(() => {
  const user = localStorage.getItem("loggedInUser");
  if (user) {
    navigate("/", { replace: true });
  }
}, []);
```

👉 Must be INSIDE component

---

# ✅ 5. NAVBAR LOGIN FIX

## ❌ Problem

Navbar not detecting login

## ✅ Fix

```js
function syncAuthFromStorage() {
  const user = JSON.parse(localStorage.getItem("loggedInUser"));

  setIsLoggedIn(!!user);
  setUserData(user || {});
}
```

---

# ✅ 6. INITIAL AUTH STATE FIX

```js
const user = JSON.parse(localStorage.getItem("loggedInUser"));

const initialAuthState = {
  isLoggedIn: !!user,
  currentUser: user,
};
```

---

# ✅ 7. DJANGO LOGIN FIX

## ❌ Wrong

```python
if user.password == password:
```

## ✅ Correct

```python
from django.contrib.auth.hashers import check_password

if check_password(password, user.password):
```

---

# ✅ 8. DJANGO REGISTER FIX

```python
from django.contrib.auth.hashers import make_password

user.password = make_password(password)
```

---

# ✅ 9. COMMON ERRORS & FIXES

| Error             | Fix                  |
| ----------------- | -------------------- |
| 400 Bad Request   | Wrong email/password |
| useEffect error   | Import it            |
| Invalid hook call | Use inside component |
| Redirect to login | Navbar not updated   |

---

# 🚀 FINAL FLOW

1. Register user
2. Password stored (hashed)
3. Login API verifies password
4. Save user in localStorage
5. Redirect to home
6. Navbar reads user
7. Show account details

---

# 🎯 RESULT

✅ Login works
✅ Register works
✅ Navbar shows user
✅ No redirect issues

---

# 👍 YOU CAN REUSE THIS FOR:

* Any React login system
* Django authentication
* Full-stack projects

---

🔥 Keep this file and reuse anytime!

@#####################################
This includes:

✅ Login fix
✅ Register fix
✅ Navbar fix
✅ Django password fix
✅ All errors + solutions

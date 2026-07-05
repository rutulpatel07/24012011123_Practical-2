# Practical-2: Activity Life Cycle & Basic UI

## AIM & Objective
Create an Android Application to demonstrate **Activity Life Cycle** functions (`onCreate`, `onStart`, etc.) and **Basic UI** styling. Observe transitions using **Logcat**, **Toast**, and **Snackbar**.

---

## Output Screenshots

### 1. LogCat Output (Lifecycle Sequence)
![Logcat Output](screenshots/logcat.png)

### 2. Toast Message Simulation
| onCreate | onResume | onDestroy |
| :---: | :---: | :---: |
| <img src="screenshots/toast_1.png" width="250"> | <img src="screenshots/toast_2.png" width="250"> | <img src="screenshots/toast_3.png" width="250"> |

### 3. Snackbar Message Simulation
| onStart | onResume | onrestart |
| :---: | :---: | :---: |
| <img src="screenshots/snackbar_2.png" width="250"> | <img src="screenshots/snackbar_1.png" width="250"> | <img src="screenshots/snackbar_3.png" width="250"> |

---

## UI Implementation Details
- **Layout:** `ConstraintLayout` with Yellow Background (`#FFFF00`).
- **TextView:** "Hello World" centered.
- **Styling:** Holo Blue Bright, 27sp, **_Bold & Italic_**.

## Lifecycle Logic (`MainActivity.kt`)
```kotlin
private fun display(msg: String) {
    Log.i("MainActivity", msg) // Logcat
    Toast.makeText(this, msg, Toast.LENGTH_SHORT).show() // Toast
    Snackbar.make(findViewById(R.id.main), msg, Snackbar.LENGTH_SHORT).show() // Snackbar
}
```

---
**Enrollment No:** 24012011123  
**Practical:** 02

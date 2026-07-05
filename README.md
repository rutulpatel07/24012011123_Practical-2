# Practical-2: Activity Life Cycle & Basic UI

## AIM
Create an Android Application to demonstrate the functions of the **Activity Life Cycle** and **Basic UI** components.

## Objective
*   Design a UI with a `TextView` centered in a `ConstraintLayout`.
*   Apply specific styling (Color, Size, Style) to the UI elements.
*   Implement and observe all Activity Life Cycle methods:
    *   `onCreate()`
    *   `onStart()`
    *   `onResume()`
    *   `onPause()`
    *   `onStop()`
    *   `onRestart()`
    *   `onDestroy()`
*   Display lifecycle transitions using **Logcat**, **Toast**, and **Snackbar**.

---

## UI Specifications
- **Activity Background:** Yellow (`#FFFF00`).
- **TextView Content:** "Hello World".
- **TextView Styling:**
    - **Color:** Holo Blue Bright (`@android:color/holo_blue_bright`).
    - **Size:** `27sp`.
    - **Style:** Bold and Italic (`bold|italic`).
    - **Alignment:** Centered in `ConstraintLayout`.

---

## Implementation Details

### 1. Activity Life Cycle Demonstration
In each lifecycle method, a helper function `display(msg: String)` is called to trigger three types of notifications:
1.  **Log Message:** Printed in the Android Studio Logcat for debugging.
2.  **Toast Message:** A short-lived popup message at the bottom of the screen.
3.  **Snackbar Message:** A modern Material Design message that appears at the bottom with the ability to interact.

### 2. Code Snippet (`MainActivity.kt`)
```kotlin
private fun display(msg: String) {
    // 1. LogCat Message
    Log.i(TAG, msg)

    // 2. Toast Message
    Toast.makeText(this, msg, Toast.LENGTH_SHORT).show()

    // 3. Snackbar Message
    val rootView = findViewById<View>(R.id.main)
    if (rootView != null) {
        Snackbar.make(rootView, msg, Snackbar.LENGTH_SHORT).show()
    }
}
```

---

## Screenshots

### 1. App UI (Main Screen)
![Main UI Output](screenshots/main_ui.png)
*Description: The "Hello World" text styled and centered on a yellow background.*

### 2. Logcat Output
![Logcat Logs](screenshots/logcat_output.png)
*Description: Observation of lifecycle methods being called in order.*

### 3. Toast Message
![Toast Message Screenshot](screenshots/toast_msg.png)
*Description: Example of a Toast message appearing during a state change.*

### 4. Snackbar Message
![Snackbar Message Screenshot](screenshots/snackbar_msg.png)
*Description: Example of a Snackbar message appearing during a state change.*

---

## How to Run
1.  Clone this repository.
2.  Open the project in **Android Studio**.
3.  Connect an Android Device or Emulator.
4.  Run the application.
5.  Check the **Logcat** tab (filter by "MainActivity") and observe the device screen while interacting with the app (e.g., pressing Home, Back, or rotating the screen).

---

## Student Details
- **Name:** [Your Name Here]
- **Enrollment No:** 24012011123
- **Practical:** 02

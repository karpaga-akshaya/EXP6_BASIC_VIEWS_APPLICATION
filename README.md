# EXP6_BASIC_VIEWS_APPLICATION

# 🔐 Android Login Navigation & Notification App

A simple and interactive Android application developed using **Android Studio and Kotlin**. The application demonstrates a login screen, input validation, **Intent-based navigation**, and Android **push notifications** after a successful login.

The project is suitable for learning and demonstrating basic Android application development concepts such as Activities, XML layouts, Intents, Toast messages, notification channels, and runtime permissions.

---

## 📱 Project Overview

The application provides a user-friendly login interface where the user can enter a username and password.

When the user clicks the **LOGIN** button:

1. The application checks whether the username and password are entered.
2. If any field is empty, an error message is displayed.
3. If both fields contain data, a **Login Successful** Toast message is shown.
4. A **Welcome Back** Android notification is displayed.
5. The entered username is passed to `HomeActivity` using an **Intent**.
6. The application navigates from the Login screen to the Home screen.

---

## 🎯 Aim

To develop an Android application that demonstrates:

* Login form design
* User input handling
* Input validation
* Toast messages
* Activity navigation using Intents
* Passing data between Activities
* Android notifications
* Notification channels
* Runtime notification permission
* Interactive Android UI using XML

---

## ✨ Features

### 🔑 Login

* Username input field
* Password input field
* Login button
* Empty-field validation
* Error messages for invalid input

### 🔔 Notification

After successful login, the application displays:

**Title:**
`Welcome Back! 👋`

**Message:**
`You have successfully logged in.`

The application creates a notification channel for Android 8.0 and later and requests notification permission on Android 13 and later.

### 🚀 Intent Navigation

The application uses an Android `Intent` to navigate from:

`MainActivity → HomeActivity`

The username entered on the Login screen is also passed to the Home screen.

### 🎨 Interactive UI

The Login screen contains:

* Welcome header
* Username field
* Password field
* Forgot Password option
* Remember Me checkbox
* Login button
* Create New Account button
* Application feature section
* Rounded cards and buttons
* Scrollable layout

---

## 🛠️ Technologies Used

| Technology          | Purpose                        |
| ------------------- | ------------------------------ |
| Android Studio      | Application development        |
| Kotlin              | Programming language           |
| XML                 | User interface design          |
| Android SDK         | Android application framework  |
| Intent              | Activity navigation            |
| Toast               | Display short messages         |
| Notification API    | Display Android notifications  |
| NotificationChannel | Manage notification categories |
| Gradle              | Project build system           |

---

## 📂 Project Structure

```text
BasicViewsApp/
│
├── app/
│   │
│   └── src/
│       └── main/
│           │
│           ├── AndroidManifest.xml
│           │
│           ├── java/
│           │   └── com/
│           │       └── example/
│           │           └── basicviewsapp/
│           │               ├── MainActivity.kt
│           │               └── HomeActivity.kt
│           │
│           └── res/
│               │
│               ├── drawable/
│               │   ├── create_button.xml
│               │   ├── edittext_background.xml
│               │   ├── features_card.xml
│               │   ├── login_button.xml
│               │   └── login_card.xml
│               │
│               ├── layout/
│               │   ├── activity_main.xml
│               │   └── activity_home.xml
│               │
│               ├── mipmap/
│               │
│               └── values/
│                   ├── colors.xml
│                   ├── strings.xml
│                   └── themes.xml
│
└── README.md
```

---

## 🧩 Main Components

### 1. MainActivity

`MainActivity.kt` is the main screen of the application.

It is responsible for:

* Loading the Login UI
* Reading username and password
* Validating user input
* Showing Toast messages
* Creating the notification channel
* Requesting notification permission
* Displaying the login notification
* Starting `HomeActivity`

---

### 2. HomeActivity

`HomeActivity.kt` is the second screen.

It receives the username from `MainActivity` and displays a personalized welcome message.

Example:

```text
Welcome, Akshay! 👋

You have successfully logged in.
```

---

## 🔄 Intent Navigation

The application uses an explicit Intent for navigation.

```kotlin
val intent = Intent(
    this,
    HomeActivity::class.java
)

intent.putExtra("USERNAME", user)

startActivity(intent)

finish()
```

### Explanation

* `Intent()` creates a request to open another Activity.
* `HomeActivity::class.java` specifies the destination.
* `putExtra()` sends the username to the next Activity.
* `startActivity()` starts the Home Activity.
* `finish()` closes the Login Activity.

---

## 🔔 Notification Implementation

The application creates a notification channel:

```kotlin
val channel = NotificationChannel(
    CHANNEL_ID,
    "Login Notifications",
    NotificationManager.IMPORTANCE_DEFAULT
)
```

The notification is then displayed after successful login.

```kotlin
val builder =
    android.app.Notification.Builder(
        this,
        CHANNEL_ID
    )
        .setSmallIcon(android.R.drawable.ic_dialog_info)
        .setContentTitle("Welcome Back!")
        .setContentText(
            "You have successfully logged in."
        )
        .setAutoCancel(true)
```

### Notification Flow

```text
User clicks LOGIN
       ↓
Input validation
       ↓
Login successful
       ↓
Create notification
       ↓
Display notification
       ↓
Navigate to HomeActivity
```

---

## 🔐 Notification Permission

For Android 13 and later, the application requests:

```xml
<uses-permission
    android:name="android.permission.POST_NOTIFICATIONS" />
```

The application also requests this permission at runtime.

This allows the user to control whether the application can send notifications.

---

## 🖥️ User Interface

The application uses an XML-based UI.

### Login Screen

The Login screen contains:

```text
┌─────────────────────────────┐
│                             │
│   Welcome Back! 👋          │
│   Login to continue         │
│                             │
│  ┌───────────────────────┐  │
│  │ 🔐 Enter Credentials  │  │
│  │                       │  │
│  │ Username              │  │
│  │ [ Enter username    ] │  │
│  │                       │  │
│  │ Password              │  │
│  │ [ Enter password    ] │  │
│  │                       │  │
│  │      Forgot Password? │  │
│  │                       │  │
│  │ ☑ Remember me         │  │
│  │                       │  │
│  │ [       LOGIN →      ] │  │
│  │                       │  │
│  │          OR           │  │
│  │                       │  │
│  │ [ Create New Account ] │  │
│  └───────────────────────┘  │
│                             │
│      Why You'll Love App?  │
│                             │
└─────────────────────────────┘
```

---

## 🧪 Input Validation

The application checks whether the user has entered both fields.

### Empty Username

If the username is empty:

```text
Enter username
```

is displayed as an input error.

### Empty Password

If the password is empty:

```text
Enter password
```

is displayed.

### Successful Login

If both fields contain data:

```text
Login Successful!
```

is displayed using a Toast.

The notification is then generated and the user is navigated to the Home screen.

---

## 📋 AndroidManifest Configuration

The application declares notification permission and both Activities.

```xml
<uses-permission
    android:name="android.permission.POST_NOTIFICATIONS" />

<application
    ...>

    <activity
        android:name=".MainActivity"
        android:exported="true">

        <intent-filter>
            <action
                android:name="android.intent.action.MAIN" />

            <category
                android:name="android.intent.category.LAUNCHER" />
        </intent-filter>

    </activity>

    <activity
        android:name=".HomeActivity"
        android:exported="false" />

</application>
```

---

## ⚙️ How to Run the Project

### Step 1: Open the Project

Open the project in **Android Studio**.

### Step 2: Sync Gradle

Allow Android Studio to finish Gradle synchronization.

### Step 3: Connect Android Device

Connect an Android phone using USB or use an Android Emulator.

### Step 4: Enable USB Debugging

If using a physical device:

```text
Settings
   ↓
Developer Options
   ↓
USB Debugging
   ↓
ON
```

### Step 5: Run the Application

Click the **Run ▶** button in Android Studio.

Select the connected device.

### Step 6: Allow Notification Permission

When Android asks for notification permission, select:

**Allow**

### Step 7: Test Login

Enter any username and password.

For example:

```text
Username: Akshay
Password: 12345
```

Click:

**LOGIN →**

The application will:

```text
Show Login Successful Toast
          ↓
Show Notification
          ↓
Open HomeActivity
```

---

## 📱 Expected Output

### Login Screen

The application displays an interactive Login screen with username and password fields.

### Successful Login

A Toast message appears:

```text
Login Successful!
```

### Notification

A notification appears:

```text
Welcome Back! 👋

You have successfully logged in.
```

### Home Screen

The application navigates to:

```text
Welcome, Akshay! 👋

You have successfully logged in.
```

---

## 📚 Concepts Demonstrated

This project demonstrates several important Android development concepts:

1. **Activity**
2. **XML Layout**
3. **EditText**
4. **Button**
5. **TextView**
6. **CheckBox**
7. **Toast**
8. **Intent**
9. **Intent Extras**
10. **Activity Navigation**
11. **Notification**
12. **NotificationChannel**
13. **Runtime Permission**
14. **AndroidManifest**
15. **Input Validation**
16. **Event Handling**
17. **Drawable Resources**
18. **Scrollable Layout**

---

## 🔮 Future Improvements

The application can be extended with:

* Real username/password authentication
* Firebase Authentication
* User registration
* Forgot password functionality
* Password visibility toggle
* Remember Me using SharedPreferences
* User profile page
* Logout functionality
* Firebase Cloud Messaging
* Custom notification icons
* Notification click actions
* Database integration
* Dark mode
* Material Design components

---

## ⚠️ Important Note

This project currently demonstrates the **login interface and navigation concept**. It does not perform authentication against a real database or server.

Any non-empty username and password can proceed to the Home screen.

For a production application, authentication should be implemented using a secure backend or authentication service.

---

## 🎓 Learning Outcome

After completing this project, you will understand how to:

* Create Android Activities
* Design interfaces using XML
* Handle button click events
* Read data from input fields
* Validate user input
* Display Toast messages
* Navigate between Activities
* Pass data using Intent
* Create Android notification channels
* Request notification permission
* Display notifications
* Organize Android project resources

---

## 👨‍💻 Project Information

**Project Name:** BasicViewsApp

**Platform:** Android

**Language:** Kotlin

**UI:** XML

**IDE:** Android Studio

**Application Type:** Login & Intent Navigation

**Main Features:** Login, Activity Navigation, Input Validation, Notifications

---

## 📄 License

This project is created for **educational and academic purposes**. You are free to modify and improve the application for learning and project demonstrations.

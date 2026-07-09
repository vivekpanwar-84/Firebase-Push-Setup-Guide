# Firebase Push Notification Setup Guide

This document covers Firebase Cloud Messaging (FCM) setup — Web + Android — and the complete fix for the Service Account Key error.

---

## Table of Contents
1. [Create a Firebase Project](#1-create-a-firebase-project)
2. [Web Push Notification Setup](#2-web-push-notification-setup)
3. [Android App Setup](#3-android-app-setup)
4. [iOS Setup](#4-ios-setup)
5. [Sending Notifications from Backend](#5-sending-notifications-from-backend)
6. [How to Get .env Variables](#6-how-to-get-env-variables)
7. [Service Account Key Creation Error — Fix](#7-service-account-key-creation-error--fix)
8. [Security Best Practices](#8-security-best-practices)

---

## 1. Create a Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com)
2. Click **Add Project**, give it a name, Google Analytics is optional
3. Once created, the dashboard will open

---

## 2. Web Push Notification Setup

### 2.1 Register Your Web App
- Project Settings → General → **Add app** → select the Web icon `</>`
- Enter an app nickname, click **Register app**
- You'll get a Firebase config:

```js
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "yourapp.firebaseapp.com",
  projectId: "yourapp",
  storageBucket: "yourapp.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef"
};
```

### 2.2 Install the SDK
```bash
npm install firebase
```

### 2.3 Create the Service Worker File (`public/firebase-messaging-sw.js`)
```js
importScripts("https://www.gstatic.com/firebasejs/10.7.0/firebase-app-compat.js");
importScripts("https://www.gstatic.com/firebasejs/10.7.0/firebase-messaging-compat.js");

firebase.initializeApp({
  apiKey: "AIza...",
  authDomain: "yourapp.firebaseapp.com",
  projectId: "yourapp",
  storageBucket: "yourapp.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef"
});

const messaging = firebase.messaging();

messaging.onBackgroundMessage((payload) => {
  self.registration.showNotification(payload.notification.title, {
    body: payload.notification.body,
    icon: "/icon.png"
  });
});
```

### 2.4 Generate a VAPID Key
- Project Settings → **Cloud Messaging** tab
- Under "Web Push certificates" → click **Generate key pair**

### 2.5 Frontend Code (Permission + Token)
```js
import { initializeApp } from "firebase/app";
import { getMessaging, getToken, onMessage } from "firebase/messaging";

const app = initializeApp(firebaseConfig);
const messaging = getMessaging(app);

async function requestPermission() {
  const permission = await Notification.requestPermission();
  if (permission === "granted") {
    const token = await getToken(messaging, {
      vapidKey: "YOUR_VAPID_KEY_HERE"
    });
    console.log("FCM Token:", token);
    // Save this token to your backend/database
  }
}

requestPermission();

// Foreground message listener
onMessage(messaging, (payload) => {
  console.log("Message received:", payload);
});
```

---

## 3. Android App Setup

### 3.1 Register the App
- Project Settings → **Add app** → Android icon
- Enter the package name (`applicationId`)
- Download `google-services.json` and place it in the `app/` folder

### 3.2 Gradle Dependencies

**Project-level `build.gradle`:**
```gradle
plugins {
  id 'com.google.gms.google-services' version '4.4.0' apply false
}
```

**App-level `build.gradle`:**
```gradle
plugins {
  id 'com.google.gms.google-services'
}

dependencies {
  implementation platform('com.google.firebase:firebase-bom:33.1.0')
  implementation 'com.google.firebase:firebase-messaging'
}
```

### 3.3 Add the Service in the Manifest
```xml
<service
    android:name=".MyFirebaseMessagingService"
    android:exported="false">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
</service>
```

### 3.4 Create the Messaging Service Class
```kotlin
class MyFirebaseMessagingService : FirebaseMessagingService() {

    override fun onNewToken(token: String) {
        super.onNewToken(token)
        // Send this token to your backend/server
        Log.d("FCM", "Token: $token")
    }

    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        remoteMessage.notification?.let {
            showNotification(it.title, it.body)
        }
    }

    private fun showNotification(title: String?, body: String?) {
        // Use NotificationCompat.Builder to display the notification
    }
}
```

---

## 4. iOS Setup

- Generate an **APNs Auth Key** from your Apple Developer account
- Firebase Console → Project Settings → Cloud Messaging → upload the **APNs Authentication Key**
- Add `GoogleService-Info.plist` to your Xcode project
- Add to your `Podfile`:
  ```ruby
  pod 'FirebaseMessaging'
  ```

---

## 5. Sending Notifications from Backend

```bash
npm install firebase-admin
```

```js
const admin = require("firebase-admin");
const serviceAccount = require("./serviceAccountKey.json");

admin.initializeApp({
  credential: admin.credential.cert(serviceAccount)
});

admin.messaging().send({
  token: "USER_FCM_TOKEN",
  notification: {
    title: "Hello!",
    body: "This is a test notification"
  }
}).then(response => console.log("Sent:", response));
```

**Easiest way to test:** Firebase Console → Cloud Messaging → **Send test message** — verify this way before writing any code.

---

## 6. How to Get .env Variables

```dotenv
FIREBASE_DATABASE_URL=
FIREBASE_SERVICE_ACCOUNT=
```

### `FIREBASE_DATABASE_URL`
(Only needed if you're using Realtime Database — not required for Firestore)

1. Firebase Console → **Build → Realtime Database**
2. Create a database (if you haven't already)
3. The URL will appear at the top:
   ```
   https://yourapp-default-rtdb.asia-southeast1.firebasedatabase.app
   ```

### `FIREBASE_SERVICE_ACCOUNT`

1. Firebase Console → ⚙️ **Project Settings** → **Service Accounts** tab
2. Click **Generate new private key**
3. A `.json` file will download:

```json
{
  "type": "service_account",
  "project_id": "yourapp",
  "private_key_id": "xxxxxxxx",
  "private_key": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n",
  "client_email": "firebase-adminsdk-xxxxx@yourapp.iam.gserviceaccount.com",
  "client_id": "1234567890"
}
```

**Option A — JSON as a single-line string in `.env`:**
```dotenv
FIREBASE_SERVICE_ACCOUNT={"type":"service_account","project_id":"yourapp",...}
```
```js
const serviceAccount = JSON.parse(process.env.FIREBASE_SERVICE_ACCOUNT);
admin.initializeApp({
  credential: admin.credential.cert(serviceAccount),
  databaseURL: process.env.FIREBASE_DATABASE_URL
});
```

**Option B — File path (recommended, simplest):**
```dotenv
FIREBASE_SERVICE_ACCOUNT=./serviceAccountKey.json
```
```js
const serviceAccount = require(process.env.FIREBASE_SERVICE_ACCOUNT);
admin.initializeApp({
  credential: admin.credential.cert(serviceAccount),
  databaseURL: process.env.FIREBASE_DATABASE_URL
});
```

---

## 7. Service Account Key Creation Error — Fix

### Error Message
> "Key creation is not allowed on this service account. Please check if service account key creation is restricted by organization policies."

### Why This Happens
This is not something you did wrong. Google applies a **"Secure by Default" organization policy** to new Firebase/Cloud projects by default — even for projects created with a personal Gmail account. This policy blocks the creation of service account key JSON files for security reasons (to reduce the risk of leaked keys).

### Fix Steps

1. Open **Google Cloud Console** (not the Firebase console):
   👉 https://console.cloud.google.com

2. Select your project from the dropdown in the top-left (the same one used in Firebase)

3. Left sidebar → **IAM & Admin → Organization Policies**
   (Or type "Organization Policies" in the search bar)

4. Search for:
   ```
   Disable service account key creation
   ```
   Constraint name: `iam.disableServiceAccountKeyCreation`

5. Click on that policy → **Manage Policy / Edit**

6. Set enforcement to **"Off"** → **Save**

7. Wait 2-3 minutes for the change to propagate

8. Go back to Firebase Console → Project Settings → Service Accounts → try **Generate new private key** again

### If the Option Isn't Visible or Is Greyed Out
This means your account falls under an invisible organization policy you can't directly edit. Solution:
- Create a **brand new Gmail account** that has never used Google Cloud/Firebase before
- Create a fresh Firebase project with that new account — new accounts often don't have this restriction

---

## 8. Security Best Practices

- The service account JSON key grants **full admin access** — never commit it publicly to GitHub
- Always add both `.env` and `serviceAccountKey.json` to **`.gitignore`**:
  ```
  .env
  serviceAccountKey.json
  ```
- If a key is accidentally leaked:
  1. Immediately **revoke/delete** it from Firebase Console → Service Accounts
  2. Generate a new key
  3. Remove the old key from anywhere it might exist (code, Slack, screenshots)
- In production, avoid uploading the `.env` file directly to your server — use your hosting platform's **Environment Variables / Secrets Manager** instead (Vercel, Railway, AWS Secrets Manager, etc.)

##Fronetend .env

# FIREBASE CONFIG
```js
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
VITE_FIREBASE_APP_ID=your_firebase_app_id
VITE_FIREBASE_MEASUREMENT_ID=your_measurement_id
VITE_FIREBASE_DATABASE_URL=https://your-project-id.firebaseio.com/
VITE_FIREBASE_VAPID_KEY=your_firebase_vapid_key_for_notifications
```

##Backend .env
```js
# Firebase Configuration
FIREBASE_SERVICE_ACCOUNT_PATH=./config/firebase-service-account.json
# Alternative: Raw JSON string for Firebase Service Account
FIREBASE_SERVICE_ACCOUNT={}
FIREBASE_DATABASE_URL=https://your-project-id.firebaseio.com/
```

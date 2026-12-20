# Dhyey AI setup

New Android Studio project: Empty Activity, package `com.dhyey.assistant`, Kotlin, Minimum SDK 26.

Put `MainActivity.kt` and `ActionHandler.kt` in `app/src/main/java/com/dhyey/assistant/`.

## Dependencies

```kotlin
implementation(platform("androidx.compose:compose-bom:2024.09.00"))
implementation("androidx.compose.material3:material3")
implementation("androidx.activity:activity-compose:1.9.2")
implementation("androidx.core:core-ktx:1.13.1")
```

## AndroidManifest.xml (above `<application>`)

```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="com.android.alarm.permission.SET_ALARM" />
<uses-permission android:name="android.permission.READ_CONTACTS" />
<uses-permission android:name="android.permission.CALL_PHONE" />

<queries>
    <intent>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent>
    <intent>
        <action android:name="android.speech.RecognitionService" />
    </intent>
    <intent>
        <action android:name="android.intent.action.TTS_SERVICE" />
    </intent>
</queries>
```

## Commands to try

- "open WhatsApp"
- "call 9876543210" (opens the dialer; you press call)
- "call Mom" (finds the contact, asks "Call Mom?", then you tap the button and say "yes" to place the call)
- "set alarm for 7 30 am"
- "search for pizza near me"
- "navigate to railway station"

Test on a real phone, since emulators often lack speech recognition.

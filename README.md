# Fall Detection Service

A comprehensive Flutter package for fall detection using device sensors with background service support. This package provides both foreground and background fall detection capabilities with customizable notifications.

## Features

- ✅ **Real-time Fall Detection**: Uses accelerometer data to detect falls
- 🔔 **Smart Notifications**: Customizable notifications with action buttons
- 🛡️ **Background Service**: Continues monitoring even when app is in background
- ⚙️ **Highly Configurable**: Customize thresholds, messages, and behavior
- 📱 **Cross-platform**: Works on Android and iOS
- 🎯 **Simple API**: Easy to integrate and use
- 🔄 **Auto-reset**: Automatic reset after configurable duration
- 🧪 **Test Mode**: Simulate falls for testing

## Installation

Add this to your package's `pubspec.yaml` file:

```yaml
dependencies:
  fall_detection_service: ^1.0.0
  flutter_local_notifications: ^18.0.1
  flutter_timezone: ^3.0.1
```

Then run:

```bash
flutter pub get
```

## Platform Configuration

### Android

#### 1. Update build.gradle files

**android/build.gradle** or **android/settings.gradle**:
```gradle
// For AGP 8.6.0+ and Kotlin 2.1.0+
buildscript {
    ext.kotlin_version = '2.1.0'
    dependencies {
        classpath 'com.android.tools.build:gradle:8.6.0'
    }
}
```

**android/app/build.gradle**:
```gradle
android {
    compileSdk 35
    
    compileOptions {
        // Required for flutter_local_notifications
        coreLibraryDesugaringEnabled true
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}

dependencies {
    // Required for desugaring
    coreLibraryDesugaring 'com.android.tools:desugar_jdk_libs:2.0.4'
    
    // Fix for Android 12L+ crash
    implementation 'androidx.window:window:1.0.0'
    implementation 'androidx.window:window-java:1.0.0'
}
```

#### 2. Update AndroidManifest.xml

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- Required permissions -->
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_HEALTH" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
    <uses-permission android:name="android.permission.USE_FULL_SCREEN_INTENT" />
    <uses-permission android:name="android.permission.VIBRATE" />
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>
    <uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />
    
    <application>
        <!-- Foreground Service -->
        <service
            android:name="com.pravera.flutter_foreground_task.service.ForegroundService"
            android:foregroundServiceType="health"
            android:exported="false"
            android:stopWithTask="false" />
        
        <!-- flutter_local_notifications receivers -->
        <receiver android:exported="false" 
                  android:name="com.dexterous.flutterlocalnotifications.ScheduledNotificationReceiver" />
        
        <receiver android:exported="false" 
                  android:name="com.dexterous.flutterlocalnotifications.ScheduledNotificationBootReceiver">
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED"/>
                <action android:name="android.intent.action.MY_PACKAGE_REPLACED"/>
            </intent-filter>
        </receiver>
        
        <receiver android:exported="false" 
                  android:name="com.dexterous.flutterlocalnotifications.ActionBroadcastReceiver" />
    </application>
</manifest>
```

#### 3. Create keep.xml (for release builds)

**android/app/src/main/res/xml/keep.xml**:
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources xmlns:tools="http://schemas.android.com/tools"
    tools:keep="@drawable/*,@mipmap/*" />
```

### iOS

#### 1. Update AppDelegate.swift

**ios/Runner/AppDelegate.swift**:
```swift
import UIKit
import Flutter
import flutter_local_notifications

@UIApplicationMain
@objc class AppDelegate: FlutterAppDelegate {
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    // Required for notification actions
    FlutterLocalNotificationsPlugin.setPluginRegistrantCallback { (registry) in
        GeneratedPluginRegistrant.register(with: registry)
    }
    
    if #available(iOS 10.0, *) {
      UNUserNotificationCenter.current().delegate = self as UNUserNotificationCenterDelegate
    }

    GeneratedPluginRegistrant.register(with: self)
    return super.application(application, didFinishLaunchingWithOptions: launchOptions)
  }
}
```

#### 2. Update Info.plist

**ios/Runner/Info.plist**:
```xml
<key>UIBackgroundModes</key>
<array>
    <string>fetch</string>
    <string>remote-notification</string>
    <string>processing</string>
</array>
```

#### 3. Update Podfile

**ios/Podfile**:
```ruby
platform :ios, '13.0'
```

## Quick Start

### 1. Basic Setup

```dart
import 'package:flutter/material.dart';
import 'package:fall_detection_service/fall_detection_service.dart';
import 'package:timezone/data/latest_all.dart' as tz;
import 'package:flutter_timezone/flutter_timezone.dart';
import 'package:timezone/timezone.dart' as tz;

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  
  // Initialize timezone (required for flutter_local_notifications)
  tz.initializeTimeZones();
  try {
    final timeZoneName = await FlutterTimezone.getLocalTimezone();
    tz.setLocalLocation(tz.getLocation(timeZoneName));
  } catch (e) {
    debugPrint('⚠️ Could not get timezone: $e');
  }
  
  // Initialize and start background service
  await BackgroundFallService.initAndStart();
  
  runApp(const MyApp());
}

// Note: Notification actions are now handled internally by FallDetectionService
// No need for separate action handlers!
```

### 2. Initialize in Your Widget

```dart
class MyHomePage extends StatefulWidget {
  @override
  _MyHomePageState createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {
  final FallDetectionService _fallService = FallDetectionService();
  bool _isRunning = false;

  @override
  void initState() {
    super.initState();
    _initializeService();
  }

  Future<void> _initializeService() async {
    // Initialize notifications
    await _fallService.initializeNotifications();
    
    // Start monitoring
    await _fallService.startMonitoring();
    
    // Start background service
    bool started = await BackgroundFallService.start();
    
    setState(() {
      _isRunning = started;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Fall Detector')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Icon(
              _isRunning ? Icons.shield : Icons.shield_outlined,
              size: 100,
              color: _isRunning ? Colors.green : Colors.grey,
            ),
            SizedBox(height: 24),
            Text(
              _isRunning ? 'Monitoring Active ✅' : 'Stopped ⭕',
              style: TextStyle(fontSize: 24),
            ),
            SizedBox(height: 32),
            ElevatedButton(
              onPressed: () async {
                if (_isRunning) {
                  await _fallService.stopMonitoring();
                  await BackgroundFallService.stop();
                } else {
                  await _fallService.startMonitoring();
                  await BackgroundFallService.start();
                }
                setState(() {
                  _isRunning = !_isRunning;
                });
              },
              child: Text(_isRunning ? 'Stop Monitoring' : 'Start Monitoring'),
            ),
            SizedBox(height: 16),
            OutlinedButton(
              onPressed: () => _fallService.simulateFall(),
              child: Text('Test Notification'),
            ),
          ],
        ),
      ),
    );
  }

  @override
  void dispose() {
    _fallService.dispose();
    super.dispose();
  }
}
```

## Advanced Usage

### Custom Configuration

```dart
// Create custom configuration
final config = FallDetectionConfig(
  fallThreshold: 25.0,  // Higher threshold for impact detection
  freefallThreshold: 1.5,  // Lower threshold for freefall
  maxBufferSize: 150,  // Larger buffer
  minAccelerationRange: 20.0,  // Larger range required
  resetDuration: Duration(seconds: 60),  // Longer auto-reset
  fallDetectedTitle: '⚠️ Fall Alert!',
  fallDetectedBody: 'A fall was detected. Are you okay?',
  imSafeButtonLabel: 'Yes, I\'m fine',
  callEmergencyButtonLabel: 'Call 911',
  backgroundServiceTitle: 'Fall Protection Active',
  backgroundServiceText: 'Monitoring your safety 24/7',
);

// Apply configuration
final fallService = FallDetectionService();
fallService.updateConfig(config);

// Also update background service config
BackgroundFallService.updateConfig(config);
```

### Using Callbacks

```dart
final fallService = FallDetectionService();

// Set up callbacks
fallService.onFallDetected = () {
  print('Fall detected!');
  // Your custom logic here
};

fallService.onUserSafe = () {
  print('User is safe');
  // Your custom logic here
};

fallService.onEmergency = () {
  print('Emergency situation!');
  // Call emergency services
  // Send SMS to contacts
  // etc.
};

fallService.onMonitoringStateChanged = (isRunning) {
  print('Monitoring state: $isRunning');
};

fallService.onSensorData = (magnitude) {
  // Monitor sensor data in real-time
  print('Current acceleration: $magnitude');
};
```

### Test Mode

```dart
// Simulate a fall for testing
_fallService.simulateFall();
```

## API Reference

### FallDetectionService

Main service class for fall detection.

#### Methods

- `initializeNotifications()` - Initialize notification system
- `startMonitoring()` - Start fall detection monitoring
- `stopMonitoring()` - Stop fall detection monitoring
- `simulateFall()` - Simulate a fall (for testing)
- `resetFallDetection()` - Reset fall detection state
- `markUserSafe()` - Mark user as safe
- `triggerEmergency()` - Trigger emergency mode
- `updateConfig(FallDetectionConfig)` - Update configuration
- `dispose()` - Clean up resources

#### Properties

- `isRunning` - Whether monitoring is active
- `fallDetected` - Whether a fall is currently detected
- `config` - Current configuration

### BackgroundFallService

Service for background fall detection.

#### Methods

- `initAndStart()` - Initialize and start background service
- `start()` - Start background service
- `stop()` - Stop background service
- `isRunning()` - Check if service is running
- `updateConfig(FallDetectionConfig)` - Update configuration

### FallDetectionConfig

Configuration class for customizing fall detection behavior.

#### Properties

- `fallThreshold` - Threshold for high acceleration (default: 20.0)
- `freefallThreshold` - Threshold for freefall (default: 2.0)
- `maxBufferSize` - Maximum sensor buffer size (default: 100)
- `minAccelerationRange` - Minimum range for fall detection (default: 15.0)
- `resetDuration` - Auto-reset duration (default: 30 seconds)
- `notificationChannelKey` - Notification channel key
- `notificationChannelName` - Notification channel name
- `notificationChannelDescription` - Notification channel description
- `fallDetectedTitle` - Title for fall notification
- `fallDetectedBody` - Body text for fall notification
- `imSafeButtonLabel` - Label for "I'm safe" button
- `callEmergencyButtonLabel` - Label for emergency button
- `imSafeButtonColor` - Color for "I'm safe" button
- `callEmergencyButtonColor` - Color for emergency button
- `backgroundServiceTitle` - Background service notification title
- `backgroundServiceText` - Background service notification text

## How It Works

The fall detection algorithm uses the device's accelerometer to detect sudden changes in acceleration patterns:

1. **Continuous Monitoring**: Monitors accelerometer data in real-time
2. **Pattern Recognition**: Looks for patterns indicating a fall:
   - High acceleration (impact)
   - Low acceleration (freefall)
   - Significant acceleration range change
3. **Smart Detection**: Uses configurable thresholds to minimize false positives
4. **Immediate Alert**: Shows notification immediately when fall is detected
5. **User Response**: Provides action buttons for user to respond
6. **Auto-reset**: Automatically resets after configured duration

## Best Practices

1. **Test Thoroughly**: Use `simulateFall()` to test notification behavior
2. **Configure Properly**: Adjust thresholds based on your use case
3. **Handle Callbacks**: Implement appropriate callbacks for your app's needs
4. **Request Permissions**: Ensure all required permissions are granted
5. **Background Service**: Keep background service running for 24/7 protection
6. **User Privacy**: Inform users about data collection and usage

## Troubleshooting

### Notifications not showing

- Check that notification permissions are granted
- Verify AndroidManifest.xml/Info.plist configuration
- Enable debug mode in configuration
- Check device notification settings

### Background service stops

- Ensure FOREGROUND_SERVICE permission is granted
- Add battery optimization exemption
- Check that foreground service type is properly configured

### False positives

- Increase `fallThreshold` value
- Increase `minAccelerationRange` value
- Adjust `freefallThreshold` if needed

## Example App

Check the `/example` folder for a complete example application demonstrating all features.

## Contributing

Contributions are welcome! Please read the contributing guide before submitting pull requests.

## License

This package is licensed under the MIT License - see the LICENSE file for details.

## Support

For issues, feature requests, or questions:
- GitHub Issues: [Report an issue](https://github.com/yourusername/fall_detection_service/issues)
- Email: your.email@example.com

## Credits

Developed with ❤️ for Flutter community.

### Dependencies

- [sensors_plus](https://pub.dev/packages/sensors_plus) - Sensor access
- [flutter_local_notifications](https://pub.dev/packages/flutter_local_notifications) - Cross-platform notifications
- [flutter_foreground_task](https://pub.dev/packages/flutter_foreground_task) - Background service
- [timezone](https://pub.dev/packages/timezone) - Timezone support for scheduled notifications

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history.



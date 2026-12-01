# Google Play Target API Policy

## Submission and availability requirements

### New app and update submission floors

From August 31, 2026, most new apps and app updates submitted to Play must target API 36 or higher, with a minimum of API 35 for Wear OS and Android Automotive OS. Android XR requires API 34 or higher from that date, and Android TV has required API 34 or higher since August 31, 2025.

### Availability floors for existing apps

From August 31, 2026, the listed minimum targets for existing apps are API 35 for mobile and Android Auto, API 34 for Wear OS and Android XR, API 33 for Android TV, and API 32 for Android Automotive OS. Below the applicable floor, new users can install only on devices running an OS at or below the app’s target API level, while previous installers can still find, reinstall, and use the app on any supported OS version.

### Conflicting Android TV availability guidance

The availability and TV-specific sections list API 33 as sufficient for existing Android TV apps. The opening summary includes API 33 TV apps among those with restricted availability, so check the app’s **Policy status** in Play Console before relying on API 33.

### Store listing message for direct links

When a new user opens a direct link to a listing on a device blocked by the target API policy, the Play Store displays a message saying the app was made for an older version of Android.

## Exceptions and distribution extensions

### Permanently private apps

Permanently private apps restricted to users in a specific organization and intended solely for internal distribution are exempt from the target API requirements.

### Automotive discoverability for shared packages

Apps that include the automotive form factor in the same package as their other form factors remain discoverable to all Play Store users under the target API policy.

### 2026 extension deadline and request form

Existing apps flagged for target API noncompliance could request continued distribution through November 1, 2026 if they planned to update to the applicable submission floor. The request form was linked from **Notifications** and from the warning or issue details under **Policy status** in Play Console.

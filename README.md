# Peak Wallpaper
Daily black & white lock-screen wallpaper of a real mountain photo (live from Wikipedia/Wikimedia Commons)
with name, elevation, range and a quote/fact.

Build: open this folder in Android Studio -> wait for Gradle sync -> Run on your phone
(or Build > Build APK(s) and install it).

Add/replace peaks in app/src/main/java/com/peakwallpaper/Peaks.kt.
Pin a specific photo with the `file` field (Commons file name, e.g. file = "Matterhorn from Domhütte - 2.jpg").

## Build the APK without a computer
Push this folder to a new GitHub repo. Open the Actions tab -> "Build APK" -> latest run ->
download the "PeakWallpaper-apk" artifact, unzip it and install app-debug.apk.

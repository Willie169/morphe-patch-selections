## Morphe Patch Selections

This repo contains my patch selections for [Morphe Patches](https://github.com/MorpheApp/morphe-patches).

### Usage

1. Install Morphe according to guides in [Morphe Patches](https://github.com/MorpheApp/morphe-patches). The last tested version by the author is v2.13.0.
2. Add the following sources with deep links or manually:
    - [adobo](https://github.com/jkennethcarino/adobo): [deep link](https://morphe.software/add-source?github=jkennethcarino/adobo)
    - [Gboard-patches](https://github.com/jasonwu1994/Gboard-patches): [deep link](https://morphe.software/add-source?github=jasonwu1994/Gboard-patches)
    - [Morning-Entree-Patches](https://github.com/Entree3k/Morning-Entree-Patches): [deep link](https://morphe.software/add-source?github=Entree3k/Morning-Entree-Patches)
    - [morphe-patches](https://github.com/bearinmindcat/morphe-patches): [deep link](https://morphe.software/add-source?github=bearinmindcat/morphe-patches)
    - [Nai64Patches](https://github.com/Nai64/Nai64Patches): [deep link](https://morphe.software/add-source?github=Nai64/Nai64Patches)
3. Download [`morphe_all_selections.json`](https://raw.githubusercontent.com/Willie169/morphe-patch-selections/refs/heads/main/morphe_all_selections.json) from this repo.
4. In Morphe, go to Settings > Advanced and enable Expert mode.
5. In Morphe, go to System > Patch selections and Import the downloaded `morphe_all_selections.json`.
6. Obtain original APKs. Refer to [Apps](#apps) for currently contained apps, the source I obtained it in my last patch, and remarks.
  * Original APKs may be downloaded from [APKPure](https://apkpure.com), [APKMirror](https://www.apkmirror.com), etc. Make sure to:
    * match your device architechture: universal or your device architechture, typically
      + arm64 or arm64-v8a for mordern phones,
      + arm, armeabi, or armeabi-v7a for older phones,
      + x86\_64 for most emulators on PCs,
      + x86 for 32-bit emulators on PCs.
    * match your Android system version.
    * match your device's dpi: 
      + Apps marked nodpi or not marked with any DPI-related info at all are meant for all devices.
      + Apps marked with dpi or dpi range are meant for specific DPIs only. You may use it if you know your device's DPI. Apps marked with 120-640dpi are typically ok for most devices.
  - Original APKs may be obtained by installing the app from Google Play or Aurora Store and letting Morphe extract from it.
7. Download app specific resources according to [App Specific Resources](#app-specific-resources).
8. Patch apps.

### Apps

Apps contained and the source I obtained it in my last patch are listed below. Those labelled deprecated are no longer maintained.
- [YouTube (`com.google.android.youtube`)](https://www.apkmirror.com/apk/google-inc/youtube/youtube-21-35-448-release/youtube-21-35-448-android-apk-download): Also install [Morphe MicroG](https://github.com/MorpheApp/MicroG-RE) to use.
- [GBoard (`com.google.android.inputmethod.latin`)](https://www.apkmirror.com/apk/google-inc/gboard/gboard-the-google-keyboard-18-8-3-1022711984-release/gboard-the-google-keyboard-18-8-3-1022711984-release-arm64-v8a-2-android-apk-download): As of 2026/12/29, exactly version 18-8-3-1022711984 is likely required. Any newer version will fail. Remove Internet Permission is not used because keyboards of many languages need to download additional resources in the initial setup.
- [MacroDroid](https://www.apkmirror.com/apk/arlosoft/macrodroid-device-automation-2/macrodroid-device-automation-5-65-9-release/macrodroid-device-automation-5-65-9-2-android-apk-download): Package name is not changed because many functionalities of it rely on it. You have to export data and uninstall the original MacroDroid and then install the patched one and import data to use it. You have to exclude MacroDroid from being updated by other app managers such as Google Play and Obtainium. Remove Internet Permission and Block ads, trackers, and analytics is not used for because doing so will cause crashes or fails when patching, and thus connections to Google may still occur. You may use VPN app such as Rethink to block its internet connections.
- [Google Maps (`com.google.android.apps.maps`)](https://www.apkmirror.com/apk/google-inc/maps/google-maps-26-44-06-1006895251-release/google-maps-26-44-06-1006895251-android-apk-download): Also install [Morphe MicroG](https://github.com/MorpheApp/MicroG-RE) to use.
- [Google Translate (`com.google.android.apps.translate`)](`https://www.apkmirror.com/apk/google-inc/translate/google-translate-10-44-66-1019099605-2-release-release/google-translate-10-44-66-1019099605-2-release-2-android-apk-download`): Also install [Morphe MicroG](https://github.com/MorpheApp/MicroG-RE) to use.
- [ONLYOFFICE (`com.onlyoffice.documents`) (deprecated)](https://apkpure.com/onlyoffice-documents/com.onlyoffice.documents)
- [RAR (`com.rarlab.rar`) (deprecated)](https://apkpure.com/rar-extractor-manager/com.rarlab.rar)
- [Earphone Alarm (`com.wixsite.ut_app.utalarm`) (deprecated)](https://apkpure.com/earphone-alarm/com.wixsite.ut_app.utalarm): Remove Internet Permission and Disable Telemetry is not used because doing so will cause crashes, and thus connections to Google may still occur. You may use VPN app such as Rethink to block its internet connections.

### App Specific Resources

- Earphone Alarm (`com.wixsite.ut_app.utalarm`) (deprecated): Download [earphone_alarm_host.txt](https://github.com/Willie169/morphe-patch-selections/raw/refs/heads/main/earphone_alarm_host.txt) and put it to `/storage/emulated/0/Download/`.

### More Patches

For more patches, check out [Morphe Community Patches](https://morphe-patches.software).


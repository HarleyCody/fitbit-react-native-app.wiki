## React-Native.

As of 08/16/2019, react-native version is 0.58.*.*, you may not have to modify Manifest and gradle files to<br/> run the app. 

## APK
If your Apk running the codes of the old version, it will be settled by:
```bash
react-native bundle --platform android --dev false --entry-file index.js --bundle-output android/app/src/main/assets/index.android.bundle --assets-dest android/app/src/main/res
```
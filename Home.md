Trouble Shooting# 

If your Apk running the codes of the old version, it will be settled by:
```bash
react-native bundle --platform android --dev false --entry-file index.js --bundle-output android/app/src/main/assets/index.android.bundle --assets-dest android/app/src/main/res
```
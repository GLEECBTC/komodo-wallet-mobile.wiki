### Install Flutter
https://flutter.dev/docs/get-started/install

### Pin Flutter version to project current (1.22.4)
```
cd %FLUTTER_DIR%
git checkout tags/1.22.4
```

### Clone project source files
```
cd %PROJECTS_DIR%
git clone git@github.com:KomodoPlatform/AtomicDEX-mobile.git
```

### Initialize Flutter project
```
cd %PROJECTS_DIR%/AtomicDEX-mobile
flutter create .
```

### Download coins_init_mm2.json file
```
sh fetch_coins.sh
```

### Download mm2 libs
The app requires `libmm2.a` library for different platforms and architectures. Latest versions of compiled, ready to use library files can be found here:
https://gitlab.com/KomodoPlatform/supernet

Download all required versions, unzip, and place each `libmm2.a` file into proper folder

 - 'macos-universal' version in `/ios/`
 - 'android-aarch64' version in `/android/app/src/main/cpp/libs/arm64-v8a/`
 - 'android-armv7' version in `/android/app/src/main/cpp/libs/armeabi-v7a/`

 ### Build and run

 coming soon...

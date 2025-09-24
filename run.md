# react native expo mopro android build fix

## what was broken
- react native 0.74.5 + expo sdk 50 incompatible
- gradle version conflicts
- expo-blur package causing build failures
- settings.gradle node.js command execution failing

## what we fixed
- downgraded react native to 0.73.6
- kept expo sdk 50
- set gradle to 8.3
- removed expo-blur package completely
- regenerated android project with expo prebuild

## final working versions
```json
"react-native": "0.73.6"
"expo": "~50.0.17"
```

gradle: 8.3

## how to run this project

### prerequisites
- node.js installed
- android studio with sdk
- android emulator or device

### setup
```bash
# clone and install
git clone [repo]
cd react-native-app
npm install --legacy-peer-deps

# set android home
export ANDROID_HOME=/path/to/android/sdk

# clean build
rm -rf node_modules android/.gradle android/app/build
npm install --legacy-peer-deps
npx expo prebuild --clean -p android

# run android
npm run android
```

### if build fails
1. check android sdk path is correct
2. ensure emulator is running or device connected
3. try: `rm -rf android/.gradle && npm run android`

### key files changed
- `package.json` - downgraded react native, removed expo-blur
- `android/gradle/wrapper/gradle-wrapper.properties` - set gradle 8.3
- regenerated entire android folder with expo prebuild

### ide warnings (ignore these)
- expo module 'release' property warning
- mopro android plugin warning
- these don't affect build or functionality

## mopro zk proof functionality
- all circuit files in `assets/keys/`
- supports circom, halo2, noir
- multiplier circuits working
- proof generation and verification intact

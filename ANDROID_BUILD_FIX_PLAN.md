# React Native 0.74.5 + Expo SDK 50 Android Build Fix Plan

## Current Issues Analysis

### Primary Problems
1. **Gradle Version Incompatibility**: React Native 0.74.5 requires Gradle 8.7+ but we're using 8.3
2. **React Native Gradle Plugin Issues**: `serviceOf` compilation errors with newer Gradle versions
3. **Expo SDK Version Mismatch**: Using SDK 50 with RN 0.74.5 creates compatibility conflicts
4. **Build Configuration Conflicts**: Mixed version dependencies causing build failures

### Root Cause
The fundamental issue is **version incompatibility cascade**:
- React Native 0.74.5 needs Gradle 8.7+
- But RN 0.74.5's Gradle plugin has `serviceOf` issues with Gradle 8.7+
- Expo SDK 50 is designed for React Native 0.73.x
- This creates an impossible compatibility triangle

## Solution Strategy

### Option 1: Downgrade to Stable Combination (RECOMMENDED)
**Target**: React Native 0.73.6 + Expo SDK 50 + Gradle 8.3

#### Steps:
1. **Downgrade React Native**
   ```bash
   npm install react-native@0.73.6
   ```

2. **Update Gradle Wrapper**
   ```properties
   # android/gradle/wrapper/gradle-wrapper.properties
   distributionUrl=https\://services.gradle.org/distributions/gradle-8.3-all.zip
   ```

3. **Clean Rebuild**
   ```bash
   rm -rf node_modules android/.gradle android/app/build
   npm install --legacy-peer-deps
   npx expo prebuild --clean -p android
   ```

4. **Test Build**
   ```bash
   npm run android
   ```

### Option 2: Upgrade to Latest Stable (ALTERNATIVE)
**Target**: React Native 0.75.x + Expo SDK 51 + Gradle 8.8

#### Steps:
1. **Upgrade Expo SDK**
   ```bash
   npm install expo@~51.0.0
   ```

2. **Upgrade React Native**
   ```bash
   npm install react-native@~0.75.0
   ```

3. **Update Dependencies**
   ```bash
   npx expo install --fix
   ```

4. **Update Gradle**
   ```properties
   # android/gradle/wrapper/gradle-wrapper.properties
   distributionUrl=https\://services.gradle.org/distributions/gradle-8.8-all.zip
   ```

### Option 3: Minimal Fix (QUICK ATTEMPT)
**Target**: Keep current versions, fix Gradle only

#### Steps:
1. **Update Gradle to 8.7**
   ```properties
   # android/gradle/wrapper/gradle-wrapper.properties
   distributionUrl=https\://services.gradle.org/distributions/gradle-8.7-all.zip
   ```

2. **Clean and Rebuild**
   ```bash
   rm -rf android/.gradle
   npx expo prebuild --clean -p android
   npm run android
   ```

## Compatibility Matrix

| React Native | Expo SDK | Gradle | Status |
|-------------|----------|--------|---------|
| 0.73.6 | 50 | 8.3 | ✅ Stable |
| 0.74.5 | 50 | 8.3 | ❌ Incompatible |
| 0.74.5 | 50 | 8.7 | ⚠️ Gradle Plugin Issues |
| 0.75.x | 51 | 8.8 | ✅ Stable |

## Implementation Plan

### Phase 1: Quick Fix Attempt (Option 3)
- Update Gradle to 8.7
- Test build
- If fails, proceed to Phase 2

### Phase 2: Stable Downgrade (Option 1)
- Downgrade React Native to 0.73.6
- Ensure Gradle 8.3
- Clean rebuild
- Test build

### Phase 3: Future Upgrade (Option 2)
- If Phase 2 works, consider upgrading to SDK 51 + RN 0.75 later
- This provides a stable migration path

## Expected Outcomes

### Success Criteria
- Android build completes without errors
- App runs on Android device/emulator
- All mopro ZK proof functionality works
- No Gradle compilation errors

### Risk Mitigation
- Keep backup of current package.json
- Document all changes for rollback
- Test incrementally after each change

## Next Steps
1. Execute Phase 1 (Gradle 8.7 update)
2. If Phase 1 fails, execute Phase 2 (RN 0.73.6 downgrade)
3. Validate build and functionality
4. Document final working configuration

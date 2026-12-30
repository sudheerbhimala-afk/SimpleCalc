# ApexCalc

ApexCalc (v7.0.1) is a clean, offline-first Android calculator and unit converter built with Jetpack Compose.

## Features

- **Everyday Calculator:** Responsive bottom keypad, chained calculations, smart clear, and copy-to-clipboard
- **Persistent Calculation Log:** Grouped by date with search and tap-to-reuse
- **18 Built-in Converters & Tools:**
  - Currency (with daily exchange rate updates), Binary Data (`B` to `PB`, 1024-based), Length, Area, Volume, Weight, Temperature, Speed, Mileage, Power, Time, Timezone
  - Scientific Calculator, Discount, EMI, Loan Prepay, Age, and BMI calculators
- **Unified Design:** Warm espresso-stone surfaces, emerald-green accents, rounded Material icons, and category-differentiated typography
- **Adaptive Layout:** Split-screen, floating-window, and tablet friendly

## Tech Stack

- Kotlin
- Jetpack Compose (Material 3 + Rounded Material Icons)
- Gradle Kotlin DSL
- SharedPreferences for local history and cached currency rates

## Run Locally

1. Open the project in Android Studio
2. Let Gradle sync complete
3. Start an emulator or connect an Android device
4. Run the `app` configuration

You can also build from the terminal:

```powershell
.\gradlew.bat assembleDebug
```

## Package

- Application ID: `com.creatorsenginelabs.simplicalc`
- Current Version: `7.0.1` (`versionCode = 8`)

## Notes

- Calculation history is stored locally on-device
- Core calculator and unit converters work completely offline; Currency conversion optionally fetches daily rates from the Frankfurter API

## Documentation

- Privacy Policy: [docs/privacy-policy.md](docs/privacy-policy.md)

---

Made in Bhimavaram · **CreatorsEngineLabs** · `creators.engine@gmail.com`

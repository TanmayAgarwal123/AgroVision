# AgroVision

An Android app that brings data-driven farming tools to a phone. A farmer enters field and soil conditions and gets machine-learning predictions back: which fertilizer to use and what crop yield to expect. The app is the client; the models run on a prediction server it talks to over HTTP.

## Features

| Feature | Status | Description |
|---|---|---|
| Fertilizer recommendation | Connected to the API | Recommends a fertilizer from temperature, humidity, moisture, soil type, crop type, nitrogen, potassium and phosphorous |
| Crop yield prediction | Connected to the API | Predicts expected output from area, state, crop, year and season |
| Crop prediction | Screen in place | Forecasting which crop suits the conditions |
| Crop price prediction | Screen in place | Anticipating market prices |
| Pest and disease detection | Described in the app | Early identification of crop problems |

The app opens with a splash screen, a walk-through slider that introduces each tool, and then the main screen with a navigation drawer.

## Architecture

The app follows MVVM:

```
Activity / Fragment  ──►  APIViewModel  ──►  ApiService (Retrofit)  ──►  prediction server
     (views)               (coroutines)        POST /predict, POST /yeild
```

| Package | Contents |
|---|---|
| `Activity/` | `SplashScreen`, `WalkThroughScreen`, `IntroActivity`, `MainActivity`, `FertilizerPredictionActivity`, `BaseActivity` |
| `Fragment/` | `FertilizerFragment`, `YeildPridiction`, `CropPrediction`, `PricePrediction`, `Model` |
| `ViewModel/` | `APIViewModel`: launches the network calls in coroutines and exposes the results |
| `API/` | `ApiService`: the Retrofit interface |
| `Model/` | Request and response data classes for the two endpoints |
| `Adapter/` | `ViewPagerAdapter` for the walk-through slider |
| `Utils/` | `Constants`, including the server base URL |

### API contract

| Endpoint | Request body | Response |
|---|---|---|
| `POST /predict` | `Temperature`, `Humidity`, `Moisture`, `SoilType`, `CropType`, `Nitrogen`, `Potassium`, `Phosphorous` (integers; soil and crop type are encoded as numbers) | Recommended fertilizer |
| `POST /yeild` | `Area`, `State_enc`, `Crop_enc`, `Year_enc`, `Season_enc` (integers; state, crop, year and season are label-encoded) | Predicted yield |

A Flask service for the fertilizer model is in [flask-hello-world](https://github.com/TanmayAgarwal123/flask-hello-world).

## Tech stack

Kotlin, Android SDK (min SDK 24, compile SDK 34), XML layouts with Material Components, ViewModel + Kotlin coroutines, Retrofit 2 with the Gson converter, Glide, Lottie animations, CircleImageView.

## Build and run

1. Clone the repository and open it in Android Studio.
   ```bash
   git clone https://github.com/TanmayAgarwal123/AgroVision.git
   ```
2. Let Gradle sync.
3. Set the base URL of your prediction server in `Utils/Constants.kt`. The URLs in the code are temporary ngrok tunnels from development and no longer resolve.
4. Run on an emulator or a device with Android 7.0 (API 24) or later.

Or from the command line:

```bash
./gradlew assembleDebug
```

The app needs the `INTERNET` and `ACCESS_NETWORK_STATE` permissions, both declared in the manifest.

## Project layout

```
app/src/main/
  java/com/learning/agrovision/   Kotlin source (packages above)
  res/layout/                     activity and fragment layouts
  res/values/strings.xml          feature titles and descriptions
  AndroidManifest.xml
app/build.gradle.kts              dependencies and SDK versions
```

# LocalMark

Drop markers with photos on a map, find places nearby and keep everything in sync across devices –
a complete Jetpack Compose app that wires Google Maps Platform and Firebase together.

## What you'll learn

- How to show a Google Map in Compose and drive its camera and markers from a ViewModel (Maps Compose)
- How to stream the device location as a `Flow` with the Fused Location Provider
- How to add place search with the Places SDK (New) and reverse-geocode a tap with the Geocoding REST API
- How to sign in with email/password or **Sign in with Google** via Credential Manager and Firebase Auth
- How to store data in Cloud Firestore with an offline cache and observe it as a `Flow`
- How to take a photo with `FileProvider`, fix its EXIF rotation, shrink it and upload it to Cloud Storage

## Requirements

| | |
|---|---|
| Device | A device or emulator with Google Play services; a physical device is recommended for the camera and GPS |
| Android | 8.0 (API 26)+ |
| Android Studio | A version that supports AGP 9.2 |
| Accounts / keys | A Google Cloud project (Maps SDK for Android, Places API (New), Geocoding API) and a Firebase project (Authentication, Firestore, Storage) |

## Getting started

```bash
git clone https://github.com/marrod-dev/LocalMark.git
```

1. Open the project in Android Studio.
2. In the Firebase Console register the app, enable **Email/Password** and **Google** sign-in,
   add your debug (and release) **SHA-1**, then put `google-services.json` in `app/`.
3. Copy `local.defaults.properties` to `local.properties` (git-ignored) and fill in:

   ```properties
   MAPS_API_KEY=...          # Maps SDK + Places SDK, restricted to your app (package + SHA-1)
   GEOCODING_API_KEY=...     # Geocoding REST API only – see Pitfalls
   GOOGLE_WEB_CLIENT_ID=...  # "Web client" OAuth ID from Firebase → Authentication → Google
   ```

   The Secrets Gradle Plugin turns these into `BuildConfig` fields and manifest placeholders.
4. Run the app, create an account (or sign in with Google), allow location and tap the map to add a marker.

## How it works

Each screen has a ViewModel that combines several `Flow`s – markers from Firestore, the device location,
the selected filters and the search radius – into one UI state. Repositories hide the Google and Firebase
SDKs; a small manual DI container (`AppContainer`) creates them once.

```mermaid
flowchart LR
    Loc[Fused Location<br/>Flow] --> VM[MapViewModel<br/>combine]
    FS[Firestore<br/>snapshots] --> VM
    Filters[filters + radius] --> VM
    VM --> UI[MapScreen<br/>Maps Compose]
    UI -- tap --> Geo[Geocoding REST] --> Sheet[Add marker sheet]
    Sheet -- photo --> Cam[TakePicture + FileProvider] --> St[Cloud Storage]
    Sheet -- save --> FS
```

### Where to look

| File | What's inside |
|---|---|
| [`ui/screens/map/MapCameraState.kt`](app/src/main/java/pl/marrod/localmark/ui/screens/map/MapCameraState.kt) | Map camera control from code |
| [`ui/screens/map/MapViewModel.kt`](app/src/main/java/pl/marrod/localmark/ui/screens/map/MapViewModel.kt) | The heart of the app: combining location, markers, filters and radius into UI state |
| [`location/LocationProvider.kt`](app/src/main/java/pl/marrod/localmark/location/LocationProvider.kt) | Fused Location Provider wrapped in a `Flow`, plus the last known location |
| [`data/repository/GeocodingRepository.kt`](app/src/main/java/pl/marrod/localmark/data/repository/GeocodingRepository.kt) | Reverse geocoding with Retrofit and kotlinx.serialization |
| [`data/repository/PlacesRepository.kt`](app/src/main/java/pl/marrod/localmark/data/repository/PlacesRepository.kt) | Place autocomplete and details with the Places SDK (New) |
| [`data/firebase/FirebaseAuthentication.kt`](app/src/main/java/pl/marrod/localmark/data/firebase/FirebaseAuthentication.kt) | Email/password and Sign in with Google (Credential Manager) |
| [`data/firebase/FirebaseProvider.kt`](app/src/main/java/pl/marrod/localmark/data/firebase/FirebaseProvider.kt) | Firebase instances and the Firestore cache settings |
| [`data/firebase/MarkersDataSource.kt`](app/src/main/java/pl/marrod/localmark/data/firebase/MarkersDataSource.kt) | Firestore reads as `Flow` (`snapshots()`) and writes |
| [`ui/screens/map/CameraLauncher.kt`](app/src/main/java/pl/marrod/localmark/ui/screens/map/CameraLauncher.kt) | Camera permission + `TakePicture` with a `FileProvider` URI |
| [`util/extensions.kt`](app/src/main/java/pl/marrod/localmark/util/extensions.kt) | EXIF rotation fix and resizing before upload |
| `ui/components/` | UI building blocks – can be skipped when you study the APIs |

## Walkthrough

Every step has a detailed guide in [`docs/`](docs/) with dependencies, core concepts and a setup checklist.

### 1. Show the map – [docs/01_google_maps.md](docs/01_google_maps.md)
`GoogleMap` from Maps Compose. Its `CameraPositionState` is wrapped in a small state holder
([`MapCameraState`](app/src/main/java/pl/marrod/localmark/ui/screens/map/MapCameraState.kt)) with
`animateToLocation`, `zoomIn` and `animateToNorth`, so the camera can be moved from code (e.g. to a search result).

### 2. Follow the user – [docs/04_location_provider.md](docs/04_location_provider.md)
After the location permission is granted, `requestLocationUpdates` is wrapped in a `callbackFlow`:
collecting it starts updates and cancelling it removes them in `awaitClose`, so there is no manual
lifecycle bookkeeping.

### 3. Search for places – [docs/03_places.md](docs/03_places.md)
The SDK is initialised once in `AppContainer`, using the new Places API:

```kotlin
Places.initializeWithNewPlacesApiEnabled(context, BuildConfig.MAPS_API_KEY)
```

### 4. Turn a tap into an address – [docs/02_geocoding.md](docs/02_geocoding.md)
A single Retrofit call to `geocode/json`. The response has many fields the app ignores, so the JSON
parser is configured with `ignoreUnknownKeys = true`.

### 5. Sign in – [docs/05_firebase_auth.md](docs/05_firebase_auth.md)
Google sign-in uses Credential Manager (`GetSignInWithGoogleOption`) to get an ID token, which is then
exchanged for a Firebase credential. Email/password goes straight to Firebase Auth.

### 6. Store markers – [docs/06_firebase_firestore.md](docs/06_firebase_firestore.md)
Markers live in a Firestore collection observed with `snapshots()`. With the persistent cache, reads are
served from disk instantly and writes made offline are synced later.

### 7. Attach a photo – [docs/08_camera_image_processing.md](docs/08_camera_image_processing.md), [docs/07_firebase_cloud_storage.md](docs/07_firebase_cloud_storage.md)
The camera app writes to a `FileProvider` URI; the app then reads the EXIF orientation, rotates and
downsizes the bitmap and uploads it to Cloud Storage, storing the download URL in the marker document.

## Permissions

| Permission | Android versions | Why |
|---|---|---|
| `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` | 6.0+ (runtime) | The user's position on the map and the search radius |
| `CAMERA` | 6.0+ (runtime) | Taking a photo for a marker |
| `INTERNET` | all | Maps, Places, Geocoding and Firebase |

## Pitfalls

- **Geocoding returns `REQUEST_DENIED`:** a REST call made with Retrofit carries no package name or SHA-1,
  so a key restricted to your Android app is always rejected. Use a separate key, restricted by API
  (Geocoding only) and with a quota, instead.
- **Sign in with Google fails silently / with a developer error:** the SHA-1 of the signing key is missing
  in Firebase. Add both the debug and the release fingerprint, then download `google-services.json` again.
- **Photos appear rotated:** `BitmapFactory` ignores the EXIF orientation. Read the orientation tag
  *before* decoding and rotate the bitmap yourself.
- **Places calls fail with an API error:** the app uses the Places API (New); it has to be enabled
  in the Google Cloud project, the legacy Places API is not enough.

## Out of scope

- **Geo queries:** Firestore has no "markers within X km" query. The app loads the collection and filters
  by distance on the device (`Location.distanceBetween`), which is fine for a sample, not for millions of markers.
- No tests, no dependency-injection framework and no modularisation – kept out to keep the APIs in focus.

## Further reading

- [Maps Compose](https://developers.google.com/maps/documentation/android-sdk/maps-compose)
- [Fused Location Provider](https://developer.android.com/develop/sensors-and-location/location)
- [Places SDK for Android (New)](https://developers.google.com/maps/documentation/places/android-sdk/overview)
- [Geocoding API](https://developers.google.com/maps/documentation/geocoding/overview)
- [Sign in with Google via Credential Manager](https://developer.android.com/identity/sign-in/credential-manager-siwg)
- [Cloud Firestore – access data offline](https://firebase.google.com/docs/firestore/manage-data/enable-offline)
- [Cloud Storage for Firebase](https://firebase.google.com/docs/storage/android/start)

---

<sub>Built with AI assistance (mostly UI and documentation), designed, reviewed and tested on real devices by me.
Part of [marrod.dev Android samples](https://github.com/marrod-dev) · Licensed under the MIT License, see [LICENSE](LICENSE).</sub>

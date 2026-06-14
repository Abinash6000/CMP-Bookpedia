# CMP-Bookpedia

A Kotlin Multiplatform application built with Compose Multiplatform, targeting Android, iOS, and Desktop from a shared codebase.

The project demonstrates cross-platform development using Clean Architecture, MVVM, Ktor, Room, and Koin while sharing UI, business logic, and data layers across all platforms.

## Screenshots
<img width="300" alt="Screenshot_20260614-184530_CMP-Bookpedia" src="https://github.com/user-attachments/assets/f0afd737-e51e-418c-aeb2-6d1e2b5297ab" />
<img width="300" alt="Screenshot_20260614-184631_CMP-Bookpedia" src="https://github.com/user-attachments/assets/45100896-1d04-4fd1-902b-a5997a6728b3" />
<img width="300" alt="Screenshot_20260614-184606_CMP-Bookpedia" src="https://github.com/user-attachments/assets/73f79b8d-ec63-4b09-b8ae-9fc1c14cdee0" />
<img width="300" alt="Screenshot_20260614-184559_CMP-Bookpedia" src="https://github.com/user-attachments/assets/60cfb17b-2532-48d4-acff-71d776f32f41" />


## Demo

Add a screen recording GIF or video here.

## Features

* Search books using the Open Library API
* View detailed information about books
* Save books locally using Room
* Shared UI and business logic across platforms
* Material 3 design with Compose Multiplatform
* Clean Architecture with MVVM
* Dependency Injection with Koin
* Offline data persistence

## Architecture

The project follows Clean Architecture and MVVM principles.

```text
Presentation (Compose UI + ViewModels)
            │
            ▼
         Domain
       (Use Cases)
            │
            ▼
        Repository
        /        \
       ▼          ▼
Remote API   Local Database
   (Ktor)        (Room)
```

### Layers

**Presentation**

* Compose Multiplatform UI
* ViewModels and state management
* User interaction handling

**Domain**

* Business logic
* Use cases
* Repository contracts
* Platform-independent models

**Data**

* Repository implementations
* Remote data source using Ktor
* Local persistence using Room

## Project Structure

```text
CMP-Bookpedia
│
├── composeApp
│   ├── commonMain
│   │   ├── book
│   │   │   ├── data
│   │   │   ├── domain
│   │   │   └── presentation
│   │   └── core
│   │
│   ├── androidMain
│   ├── iosMain
│   └── desktopMain
│
└── iosApp
```

### Modules

| Module      | Description                               |
| ----------- | ----------------------------------------- |
| commonMain  | Shared UI, business logic, and data layer |
| androidMain | Android-specific implementations          |
| iosMain     | iOS-specific implementations              |
| desktopMain | Desktop-specific implementations          |
| iosApp      | Native iOS entry point                    |

## Tech Stack

| Category             | Technology                        |
| -------------------- | --------------------------------- |
| Language             | Kotlin                            |
| UI                   | Compose Multiplatform, Material 3 |
| Architecture         | Clean Architecture, MVVM          |
| Dependency Injection | Koin                              |
| Networking           | Ktor                              |
| Database             | Room                              |
| Image Loading        | Coil                              |
| Serialization        | Kotlinx Serialization             |

## Getting Started

### Android

1. Open the project in Android Studio.
2. Select the Android run configuration.
3. Run the application on a device or emulator.

### iOS

1. Open `iosApp/iosApp.xcodeproj` in Xcode.
2. Select an iOS simulator or device.
3. Build and run the project.

### Desktop

```bash
./gradlew :composeApp:run
```

## API

Book data is fetched from the Open Library API.

https://openlibrary.org/

## Future Improvements

* Pagination support
* Favorites synchronization across platforms
* Advanced filtering and sorting
* Enhanced offline caching
* Tablet and large-screen optimizations

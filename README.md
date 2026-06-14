# DoggoFinder

**DoggoFinder** is a native iOS application designed to support people in finding lost dogs by creating a centralized communication platform between dog owners and finders.
The project was developed as part of my **Bachelor’s Thesis in Computer Engineering** at the **University of Salerno**.

---

## Overview

Every year, thousands of dogs go missing, and existing search methods (such as paper flyers or social media posts) are often inefficient and fragmented.
**DoggoFinder** aims to simplify and accelerate the search process by combining **AI-based breed recognition**, **geolocation**, and **real-time cloud synchronization** into a single intuitive mobile application.

The app allows users to:

* Publish and manage **missing dog reports**
* Use **AI recognition** to identify the dog’s breed from an image
* Automatically **pre-fill report fields** using AI-extracted characteristics
* View and filter announcements by **location, breed, or date**
* Explore a **map view** with lost dog reports and points of interest (veterinarians, pet shops, etc.)
* Search for matching reports automatically using **AI similarity detection**

---

## Core Features

| Feature                           | Description                                                                          |
| --------------------------------- | ------------------------------------------------------------------------------------ |
|  **AI-based Breed Recognition**   | Uses a CoreML model trained with CreateML to identify dog breeds directly on-device. |
|  **Automated Report Search**      | Finds similar lost dog reports based on visual and textual data.                     |
|  **Map Integration**              | Displays reports and relevant locations using MapKit and CoreLocation.               |
|  **Photo Management**             | Allows uploading images from camera or gallery via PhotoKit.                         |
|  **Firebase Backend**             | Provides authentication, Firestore database, and cloud storage.                      |
|  **User Management**              | Supports guest access, user registration, login, and personal dashboards.            |
|  **Offline Support**              | Stores reports locally using SwiftData and synchronizes upon reconnection.           |

---

## Technologies

**Software Stack**

* **Swift / SwiftUI** — main development language and declarative UI framework
* **Xcode** — IDE for building and debugging
* **CreateML & CoreML** — for AI model training and on-device inference
* **Vision** — for image analysis and recognition
* **PhotoKit** — for photo capture and selection
* **MapKit & CoreLocation** — for geolocation and map-based features
* **Firebase** — for backend, authentication, and cloud database
* **SwiftData** — for local data persistence and offline mode
* **Figma** — for UI/UX design and prototyping
* **GitHub** — for version control and collaboration

**Hardware**

* MacBook Air (M2) — development and training
* iPad Air (5th gen) — testing
* iPhone 11 — deployment and debugging

---

## AI Model

The AI model was trained using **Apple CreateML**, based on a dataset of labeled dog breed images.
After validation, the model was exported as a `.mlmodel` file and integrated into Xcode via **CoreML** and **Vision** frameworks.
The prediction process is performed **entirely on-device**, ensuring privacy and fast response times.

---

## Real-Time Database

DoggoFinder uses **Firebase Firestore** to manage:

* User profiles
* Lost dog reports
* Images and metadata
* Real-time updates across all connected devices

Offline data persistence is supported through **SwiftData**, ensuring functionality even without internet connectivity.

---

## User Interface

The UI was designed using **Figma** and implemented in **SwiftUI** to provide:

* A clean, modern, and responsive experience
* Reusable and modular components
* Dynamic content updates through SwiftUI bindings

---

## Testing and Debugging

* **Device simulators** and **live preview** in Xcode were used for rapid iteration.
* **Firebase Crashlytics** and **DebugView** monitored runtime performance and user behavior.
* Manual testing was performed on iPhone 11 and iPad Air devices.

---

## Academic Context

This project was developed as part of the **Bachelor’s Thesis** at the
**University of Salerno — Department of Information and Electrical Engineering and Applied Mathematics (DIEM)**.
Supervisors:

* **Prof. Luca Greco** (Advisor)
* **Ing. Ignazio Finizio** (Co-advisor)
* **Angelo Infante** (Candidate)

**Academic Year:** 2023/2024

---

## Future Improvements

* Expansion to Android via cross-platform frameworks (e.g., Flutter or React Native)
* Integration with APIs from local shelters or rescue associations
* Improved AI accuracy with larger datasets
* Push notifications for nearby reports
* Enhanced community interaction features

---

## License

This project is distributed for academic and educational purposes only.
All rights reserved © 2024 Angelo Infante.

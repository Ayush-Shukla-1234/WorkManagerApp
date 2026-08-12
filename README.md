# WorkManagerApp - Android Background Processing

A native Android application demonstrating background task scheduling using **Android Jetpack WorkManager**. The app illustrates passing input data into a background worker, executing long-running operations off the UI thread, and returning output data to update the user interface.

## 🚀 Features
* **Background Processing:** Guarantees task execution even if the application UI is closed or the device restarts.
* **Input Data Transfer:** Passes parameters (`max_limit`) dynamically into the background worker.
* **Output Data Handling:** Captures output status messages (`Result.success(dataToSend)`) back from the worker to update the UI state.
* **Thread Safety:** Offloads computationally intensive loops away from the Main UI Thread to ensure smooth application performance.

## 🛠 Tech Stack
* **Language:** Java
* **Architecture Components:** Android Jetpack WorkManager
* **UI Components:** Material Design, ConstraintLayout

Screenshot :
<img width="1920" height="1080" alt="Screenshot from 2026-08-13 00-51-16" src="https://github.com/user-attachments/assets/e177af5e-4120-4079-a0ef-56bb0e7b6619" />

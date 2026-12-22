# Biteful

A food ordering app for Android, written in Java.

## Features

- Browse restaurants by category and view their menus
- Customize items before adding them to the cart
- Cart that updates in real time through Firestore
- Favorites, order history and search history
- Unit tests for the cart total calculation

## Built with

Java, Android SDK (min 24, target 36), Firebase Firestore, Navigation Component, Material Components, Glide, JUnit

## Run it locally

1. Clone the repository and open it in Android Studio.
2. Create a Firebase project with Firestore, add an Android app with the package name `msku.ceng.madlab.biteful`, and replace `app/google-services.json` with your own file.
3. Run the app on an emulator or a device with Android 7.0 or later.

## Known limitations

This is a learning project. Restaurants and menus are sample data in the code, and there are no user accounts, so everyone using the same Firebase project shares one cart. Checkout is simulated.

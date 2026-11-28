# Assignment 7 - React Native Maps

## Overview

This application was developed for ACS-5413 Mobile Development to demonstrate map integration, interactive markers, and programmatic map navigation using React Native and Expo.

## Features

- Interactive Google Maps integration.
- Initial map region centered on the University of Oklahoma campus.
- Focus button located in the top-left corner that navigates to the University of Tulsa football stadium.
- Four interactive markers located throughout Oklahoma.
- Marker popups displaying the name of each location.
- Map zooming and panning.

## Map Locations

- Gaylord Family Oklahoma Memorial Stadium
- H. A. Chapman Stadium
- Boone Pickens Stadium
- Paycom Center

## Technologies Used

- React Native
- TypeScript
- Expo SDK 54
- Expo Router
- React Native Maps
- Android Studio Emulator

## Running the Application

1. Clone the repository.
2. Install dependencies using `npm install`.
3. Start the application using `npx expo start`.
4. Press `a` to launch the Android emulator.

## Project Structure

- `app/index.tsx` - Main map screen, marker rendering, and focus functionality.
- `app/_layout.tsx` - Navigation and header configuration.
- `assets/markers.ts` - Marker names and geographic coordinates.

## Reference

[React Native Maps Tutorial - Galaxies.dev](https://galaxies.dev/react-native-maps)

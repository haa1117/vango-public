# Technical Case Study

## Context

Daily van transport is often arranged informally, with little to check a driver against.

## Goal

Make drivers verifiable and trips visible.

## Approach

One Flutter app for four roles on Firebase, with document checks, fare bounds and live location.

## Key decisions

- **Four roles in one app.** role-based routing in one Flutter app, with access enforced by Firebase security rules that have their own tests.
- **Trust through documents.** drivers upload documents, admins approve them, and expiry is tracked so an expired document restricts trips.
- **Two languages, two directions.** localised strings with right-to-left layout, in light and dark themes.

## Technology

| Layer | Technology |
|---|---|
| App | Flutter, Dart, Riverpod, go_router |
| Backend | Firebase Auth, Firestore, Realtime Database, Storage, Messaging, Cloud Functions (Node) |
| Maps and location | google_maps_flutter, flutter_map, geolocator |
| Sign-in | Google sign-in |

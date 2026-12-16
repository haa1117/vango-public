<div align="center">

# Vango: Verified Van Transport

**An Android and web app for booking verified vans and following trips live.**

**Android · Web**<br/>
Flutter · Dart · Firebase

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Web](https://img.shields.io/badge/Web-4A5568)

<img src="assets/screenshots/vango-fare.webp" width="230" alt="Seat booking screen with fare negotiation" />
&nbsp;&nbsp;&nbsp;
<img src="assets/screenshots/vango-pickup.webp" width="230" alt="Pickup selection screen with a map" />
<br/><sub>App screens with sample data.</sub>

</div>

---

## Links

- Web app: [vango-7a661.web.app/app](https://vango-7a661.web.app/app/)

## Project at a Glance

| | |
|---|---|
| **What it is** | Van pick-up and drop booking with verified drivers |
| **Platforms** | Android and web |
| **Roles** | Riders, parents, drivers and admins |
| **Languages** | English and Urdu, including right-to-left |

## Project Showcase

The images are app screens filled with sample data. Map data is from OpenStreetMap contributors.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/vango-fare.webp" width="200" alt="Seat booking screen with fare negotiation"/><br/><sub><b>Fare</b><br/>Negotiate within a set band</sub></td>
    <td align="center"><img src="assets/screenshots/vango-pickup.webp" width="200" alt="Pickup selection screen with a map"/><br/><sub><b>Pickup</b><br/>Choose a stop</sub></td>
    <td align="center"><img src="assets/screenshots/vango-documents.webp" width="200" alt="Driver document screen with expiry status"/><br/><sub><b>Documents</b><br/>Driver verification</sub></td>
    <td align="center"><img src="assets/screenshots/vango-trip.webp" width="200" alt="Trip completed screen"/><br/><sub><b>Trip</b><br/>Completed summary</sub></td>
  </tr>
</table>

## Key Features

- **Verification.** Drivers upload documents for admin approval, with expiry dates.
- **Booking.** Find a driver, book a seat, negotiate within the admin-set band.
- **Live trips.** Follow the van on a map, with SOS and chat.
- **Family.** Parents invite their children and follow along.
- **Feedback.** Ratings and complaints.

## Engineering Highlights

### Four roles in one app
- **Problem:** riders, parents, drivers and admins need different screens and different rights to the same trips.
- **Approach:** role-based routing in one Flutter app, with access enforced by Firebase security rules that have their own tests.
- **Outcome:** one code base with clear boundaries.

### Trust through documents
- **Problem:** a booking service is only as good as its drivers' checks.
- **Approach:** drivers upload documents, admins approve them, and expiry is tracked so an expired document restricts trips.
- **Outcome:** verification stays current rather than one-off.

### Two languages, two directions
- **Problem:** Urdu reads right to left and layouts must mirror correctly.
- **Approach:** localised strings with right-to-left layout, in light and dark themes.
- **Outcome:** the same features work in both languages.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Vango: Verified Van Transport system overview" width="900" />
</p>

```mermaid
flowchart TD
    subgraph L0["Flutter app"]
        N0_0["Rider"]
        N0_1["Parent"]
        N0_2["Driver"]
        N0_3["Admin"]
    end
    subgraph L1["State"]
        N1_0["Riverpod"]
        N1_1["go_router"]
    end
    subgraph L2["Firebase"]
        N2_0["Auth"]
        N2_1["Firestore"]
        N2_2["Realtime DB"]
        N2_3["Functions"]
    end
    subgraph L3["Maps"]
        N3_0["Google Maps"]
        N3_1["OpenStreetMap"]
    end
    L0 --> L1
    L1 --> L2
    L2 --> L3
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| App | Flutter, Dart, Riverpod, go_router |
| Backend | Firebase Auth, Firestore, Realtime Database, Storage, Messaging, Cloud Functions (Node) |
| Maps and location | google_maps_flutter, flutter_map, geolocator |
| Sign-in | Google sign-in |

## Documentation

| Read | For |
|---|---|
| [Product overview](docs/PRODUCT_OVERVIEW.md) | What it does and for whom |
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | Context, approach and key decisions |
| [Architecture](docs/ARCHITECTURE.md) | Layers and flows |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |

## Source Code

This repository is a portfolio case study. No source code is included. See [RIGHTS.md](RIGHTS.md) for usage terms.

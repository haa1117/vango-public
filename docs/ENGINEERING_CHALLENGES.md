# Engineering Challenges

## 1. Four roles in one app

**Problem:** riders, parents, drivers and admins need different screens and different rights to the same trips.

**Approach:** role-based routing in one Flutter app, with access enforced by Firebase security rules that have their own tests.

**Trade-off:** rules become a significant part of the system.

**Outcome:** one code base with clear boundaries.

## 2. Trust through documents

**Problem:** a booking service is only as good as its drivers' checks.

**Approach:** drivers upload documents, admins approve them, and expiry is tracked so an expired document restricts trips.

**Trade-off:** admins have ongoing review work.

**Outcome:** verification stays current rather than one-off.

## 3. Two languages, two directions

**Problem:** Urdu reads right to left and layouts must mirror correctly.

**Approach:** localised strings with right-to-left layout, in light and dark themes.

**Trade-off:** every screen needs checking in both directions.

**Outcome:** the same features work in both languages.

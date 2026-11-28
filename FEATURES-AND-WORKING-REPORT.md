# RideMesh — Features & How the App Works

**Project:** RideMesh  
**Purpose:** Dynamic carpooling and shared-commute discovery, focused on Greater Noida, Noida and nearby Delhi NCR routes  
**Prepared:** 28 November 2026  
**Basis:** Current application screens, services, configuration and project README

> **Important context:** RideMesh has a broad, interactive prototype with working matching and fare-calculation logic. Several screens also use sample data or simulated actions. This report calls those differences out so that demo behavior is not mistaken for a live transport, payment or emergency-response service.

## 1. Executive summary

RideMesh helps a commuter find a driver travelling in a similar direction, compare shared rides, choose a convenient pickup point and send a request. Drivers can publish a ride, review incoming requests and view ride and earnings dashboards. The app is designed around the Greater Noida–Noida corridor and Indian transport options.

Its main differentiator is **explainable carpool matching**: candidates are filtered for feasibility and ranked using route, time, pickup, seat-capacity, waiting and detour measures. A separate pickup optimizer ranks possible meeting points. The interface also includes safety, chat, payment, ride history, sustainability and research-evaluation screens.

## 2. Who uses it

- **Passenger:** Searches for a trip, compares options, requests a seat, tracks the ride and rates the trip.
- **Driver:** Publishes a planned ride, handles passenger requests, manages an active trip and views earnings.
- **Both:** The app has separate passenger and driver modes; a combined-role user can switch between them.

## 3. Passenger journey: from opening the app to finishing a ride

1. **Open and sign in.** A splash screen and onboarding introduce the service. Login and sign-up screens lead into role selection. Returning sessions and the selected role/mode are stored locally; demo accounts are available for walkthroughs.
2. **Enter a trip.** On the passenger home screen, choose pickup and destination, swap them if needed, select “now” or a scheduled time, and set the passenger count. The interface includes popular NCR places and a location picker.
3. **Choose preferences.** Select a vehicle category and optionally adjust maximum detour, walking distance, time flexibility, AC, music, smoking and female-driver preferences.
4. **Search for candidates.** RideMesh obtains available ride candidates and runs them through the matching engine. Search is user-triggered; it does not automatically book a ride.
5. **Compare results.** Results can be ranked by best match, cheapest, fastest or closest. Cards show details such as driver, vehicle, seats, estimated cost, ETA and compatibility information; an explanation can expose match factors.
6. **Choose a pickup point.** The pickup-point screen compares the requested location with candidate corridor hubs using estimated passenger walking distance, driver detour and accessibility.
7. **Review and request.** Driver details and a trip summary lead to an explicit request/confirmation step. A request record is created through the ride-request service. In a configured backend this is stored in Firestore; without Firebase it uses local browser storage.
8. **Wait for the driver.** A request status and notification are shown. The prototype also provides a button to simulate driver acceptance so a demo can continue without a second live user.
9. **Track and finish.** The tracking screen shows the trip map, driver information and trip actions. Chat and safety screens are available; a completed-ride screen leads to a rating. History, profile, settings, payment and impact screens provide additional account features.

## 4. Driver journey

1. **Enter Driver mode.** The driver dashboard presents an online/offline control, a map, ride/request actions and summary cards.
2. **Publish a ride.** On “Create a Ride,” enter the route, date, departure time, seats and route preference, then confirm publishing. The ride service writes a ride record to Firestore when configured, or local storage in offline mode.
3. **Review requests.** The incoming-requests screen presents passenger requests. The request service supports accepting, declining and cancelling requests, with in-app notifications for the other party.
4. **Manage the trip.** The active ride screen is role-aware: the driver view presents passenger and navigation/end-ride actions; the passenger view presents driver, chat and cancellation actions.
5. **Review performance.** Driver mode has ride/earnings screens and a profile. Earnings displayed in the current UI are sample figures rather than evidence of settled real-world payments.

## 5. Feature inventory

### Trip discovery and matching

- Pickup and destination entry, swapping, saved/recent and popular places.
- “Ride now” and scheduling controls, passenger count and bike/auto/cab categories.
- Search filters for time flexibility, maximum detour/walking distance and ride preferences.
- Candidate sorting and visible match explanations.
- A weighted matching engine with hard feasibility checks for availability, seats, time window, origin/destination proximity, detour and vehicle category.
- Fare estimation and savings comparisons.

The matching weights in `src/services/matchingEngine.js` are: route 0.35, time 0.25, pickup 0.15, capacity 0.10, waiting penalty 0.08 and detour penalty 0.07. These are deterministic algorithmic calculations, not a call to a hosted generative-AI model.

### Pickup and maps

- Pickup alternatives are ranked using estimated walk, estimated driver detour and accessibility.
- The map component supports pan/zoom and map modes for passenger, driver, location picking, pickup selection and tracking.
- Device location can be requested through browser geolocation when the user grants permission.

**Map provider clarification:** The component in `src/components/common/GoogleMapView.jsx` loads the Google Maps JavaScript API when `VITE_GOOGLE_MAPS_API_KEY` is supplied; without it, the component uses its interactive fallback. I did not find an OpenStreetMap tile integration in the inspected implementation, although the README describes OpenStreetMap. Treat the README map-provider claim as needing confirmation/update before presenting it as a live capability.

### Booking, ride status and communication

- Explicit passenger ride-request flow and driver accept/decline actions.
- Ride lifecycle states and role-aware transition validation in `src/services/rideLifecycle.js`.
- In-app notifications, request status, chat, ride history, trip completion and ratings.
- Share-trip, call/chat, cancellation, route-deviation and emergency screens are present in the UI.

### Driver and account features

- Passenger/driver role choice and mode-aware navigation.
- Driver dashboard, ride publishing, incoming requests and earnings view.
- Profile and settings screens, theme preference and session/role persistence.
- Authentication service supports Firebase email/password and Google sign-in when configured, plus local/demo behavior. The Apple sign-in wrapper currently delegates to Google sign-in; it is not a separate Apple authentication integration.

### Payment and sustainability

- Payment screen offers UPI, card, wallet and net-banking choices.
- Fare calculator provides an itemized shared-cost estimate.
- Passenger impact dashboard estimates rides, distance, CO₂, fuel and money saved.
- Driver earnings dashboard shows weekly/monthly/yearly views and summary figures.

### Activity and evaluation

- AI commute-insight screen with commute recommendations and traffic copy.
- Research/evaluation screen can run a deterministic scenario benchmark and export CSV or JSON.
- Test coverage in `test/matching.test.js` includes matching constraints/ranking, pickup optimization, fare calculation, ride-state transitions, route-deviation checks and benchmark export.

## 6. How the main logic works

### Matching

1. The ride service fetches rides from its data source. If no stored rides are available, it can use the built-in `STARTER_RIDES` dataset.
2. The matching engine rejects candidates that fail hard checks, such as insufficient seats, an incompatible departure time, a route too far away, excessive detour or a mismatched vehicle category.
3. For feasible candidates, it calculates normalized route/time/pickup/capacity measures and waiting/detour penalties.
4. It computes a compatibility score, sorts recommendations and prepares an explanation for the result card.
5. The passenger selects an option; the algorithm recommends but does not itself make the booking.

### Pickup-point ranking

The pickup optimizer starts with the requested pickup and checks known Greater Noida–Noida transit/commercial hubs. It estimates walking distance and driver detour, then scores the candidates to balance convenience and route efficiency. These are estimates based on configured place coordinates and formulas, not live road-routing guarantees.

### Ride requests and lifecycle

A confirmed request is represented as a ride-request record. The service can update it to accepted, declined or cancelled and create corresponding in-app notifications. The lifecycle helper validates which actor may move a ride between states; it is a client-side guard, not a substitute for server-side authorization.

### Data and persistence

When Firebase configuration is present, the app initializes Firebase Authentication, Firestore and Storage; its service layer reads/writes collections such as users, vehicles, rides, ride requests, chats, notifications and ratings. When credentials are absent, helper functions fall back to `localStorage` for many reads and writes. That makes a local/demo walkthrough possible, but local data is limited to that browser and is not shared with other users.

## 7. What is live, what is demo, and what needs configuration

| Area | What the code currently supports | What to keep in mind |
|---|---|---|
| Core matching and fare logic | Deterministic calculations with automated tests | It is algorithmic decision support, not a trained/hosted AI service. |
| Ride candidates | Firestore query when configured; built-in starter rides otherwise | Starter rides and profiles are sample data, not verified live drivers. |
| Authentication | Firebase-backed paths when configured; local fallback and demo sign-in | Configure Firebase before treating accounts as production identities. |
| Maps | Google Maps JavaScript API when its key is configured; interactive fallback otherwise | Map key is `VITE_GOOGLE_MAPS_API_KEY`; the README's OpenStreetMap claim does not match the map component inspected. |
| Location | Browser geolocation request | Requires browser/device permission and may fail or be unavailable. |
| Booking | Request persistence and notifications through the service layer | A demo acceptance action can advance the screen without an independent driver accepting in real time. |
| Live tracking | Tracking interface and moving-marker/ETA presentation | The inspected tracking screen updates ETA/distance/progress on a timer; do not assume production-grade live GPS tracking. |
| Route deviation | A reusable corridor-distance calculation exists | A working end-to-end live telemetry feed and dispatch response were not established by this review. |
| Emergency SOS | Confirmation screen and on-screen status feedback | The inspected action changes UI state; it does not establish that police, emergency services or contacts are actually notified. Do not rely on it for emergencies. |
| Payment | Razorpay Checkout path if configured; simulated success fallback otherwise | The fallback is a simulation, not a real charge. A production gateway requires server-created orders and server-side signature verification; the visible client-generated order path is not production payment settlement. |
| Chat/notifications | Service methods use Firebase/local persistence and periodic refresh in parts of the UI | Default conversations and notifications are sample content; periodic refresh is not proof of guaranteed real-time delivery. |
| Earnings/impact/insights | Service calculations and dashboard presentation | Several displayed totals, charts and recommendations are seeded examples. They should not be represented as audited account history or a live forecast without data wiring. |
| KYC and safety | Safety/profile/vehicle-related UI and supporting service structure | The inspected screens do not establish an operational verification team or real emergency-response process. |

### Before a real public launch

1. Configure Firebase project credentials, security rules and role-aware server-side authorization.
2. Decide and align the map provider, add the correct key/configuration, and update the README to match the shipped implementation.
3. Move payment order creation and verification to a trusted backend; disable simulated-success behavior in production.
4. Connect tracking to consented, authenticated GPS updates and test loss-of-signal, stale-location and route-deviation behavior.
5. Replace the SOS success message with an actual, tested response integration—or clearly label it as a demo control.
6. Replace starter rides, sample profiles, history, earnings, notifications and insights with real service data; label any remaining examples.
7. Test complete passenger and driver flows across browsers and Android devices, including permission-denied and offline cases.

## 8. Application screens at a glance

The screen router in `src/App.jsx` includes:

- **Getting started:** Splash, three onboarding screens, login, sign-up and role selection (screens 1–7).
- **Passenger trip flow:** Home, filters, ride results, driver details, pickup map, confirmation, request status, tracking, route-deviation alert, SOS, chat, completion, rating and ride history (screens 8–21).
- **Driver and account:** Driver dashboard, create ride, activity/AI/evaluation, sustainability/earnings, profile and settings (screens 22–27).
- **Payment:** Payment screen (screen 30).

## 9. Project structure and running locally

- `src/components/screens/` — app screens and user journeys.
- `src/components/common/` — reusable map, navigation, notification, location and modal components.
- `src/context/RideMeshContext.jsx` — shared navigation, session, search, ride and mode state.
- `src/services/` — matching, geospatial utilities, fares, rides, requests, auth, chat, payments and related logic.
- `src/firebase/` — Firebase initialization and service helpers.
- `android/` — Capacitor Android project.
- `test/` — Node.js tests for core logic.

The web app uses Vite. Run `npm install`, then `npm run dev`. For Firebase-backed behavior, copy `.env.example` to `.env` and set the Firebase values. To use the Google Maps JavaScript API, also configure `VITE_GOOGLE_MAPS_API_KEY` (not currently listed in `.env.example`). Keep private credentials out of version control.

## 10. Bottom line

RideMesh is a promising carpooling prototype with a substantial passenger/driver interface and a useful deterministic matching core. Its strongest demonstrable capabilities are ride-candidate ranking, transparent match factors, pickup-point scoring, fare estimates and role-aware screen flows. The principal production gaps are the reliance on example data/simulations in several journeys and the need to verify Firebase, map, payment, live-location and emergency integrations end to end.

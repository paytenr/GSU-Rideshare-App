# SWE Code Audit Report

> This report is based on a static review of the project files available at the time of the audit. The application was not run as part of this review. The report is intended to help identify areas for further review; it is not a course grade or a guarantee of runtime correctness.

## 1. Audit information

| Field | Value |
| --- | --- |
| Auditor | SWE Code Auditor |
| Version | 1.0.2 |
| Project | GSU-Rideshare-App |
| Audit date | 2026-11-26 |
| Scope | Full project |
| Main language(s) | Java, JavaScript/JSX, SQL |

## 2. Summary

The audit reviewed the React frontend, Spring Boot backend, JPA entities and repositories, security configuration, configuration/SQL files, and the available class and sequence diagrams. The core ride model and ride-request flow are substantially represented in source code: the backend has ride search, ride creation, ride request, acceptance, decline, and cancellation operations, and the frontend exposes login, ride search, and join-ride actions. The most important gaps are that the class diagram contains payment, rating, matching, passenger/driver, and notification concepts that are not implemented as complete source components, and the sequence diagram's confirmation and notification flows are only partly represented. Error handling is also inconsistent: JWT parsing failures are silently ignored and no centralized API exception handler was found.

## 3. Audit status

| Area | Status | Summary |
| --- | --- | --- |
| Class diagram and implementation | Needs improvement | Core User, Vehicle, Ride, and RideRequest structures are represented, but several diagram concepts and relationships are missing or only loosely represented. |
| Sequence diagram(s) and feature implementation | Issue identified | Search and ride-request entry flows are implemented, but the confirmation/notification lifecycle shown by the sequence diagram is incomplete in the inspected application. |
| Naming conventions | Compliant | Java classes, methods, fields, enums, and frontend functions generally follow the conventions of their respective languages. |
| Exception and error handling | Needs improvement | Most API validation uses explicit exceptions or frontend alerts, but JWT exceptions are silently ignored and no centralized exception handler was found. |
| Code organization | Needs improvement | Responsibilities are generally separated by package in the backend, while the frontend is concentrated in one large component and one controller is very dense. |

## 4. Project files reviewed

### Source files

- `README.md`
- `pom.xml`
- `src/main/java/gsurideshare_backend/GsurideshareBackendApplication.java`
- `src/main/java/gsurideshare_backend/controller/AuthController.java`
- `src/main/java/gsurideshare_backend/controller/RideController.java`
- `src/main/java/gsurideshare_backend/controller/RideRequestController.java`
- `src/main/java/gsurideshare_backend/controller/UserController.java`
- `src/main/java/gsurideshare_backend/controller/VehicleController.java`
- `src/main/java/gsurideshare_backend/model/BaseEntity.java`
- `src/main/java/gsurideshare_backend/model/User.java`
- `src/main/java/gsurideshare_backend/model/Vehicle.java`
- `src/main/java/gsurideshare_backend/model/Ride.java`
- `src/main/java/gsurideshare_backend/model/RideRequest.java`
- `src/main/java/gsurideshare_backend/model/Role.java`
- `src/main/java/gsurideshare_backend/model/RideStatus.java`
- `src/main/java/gsurideshare_backend/model/RequestStatus.java`
- `src/main/java/gsurideshare_backend/repository/UserRepository.java`
- `src/main/java/gsurideshare_backend/repository/VehicleRepository.java`
- `src/main/java/gsurideshare_backend/repository/RideRepository.java`
- `src/main/java/gsurideshare_backend/repository/RideRequestRepository.java`
- `src/main/java/gsurideshare_backend/security/SecurityConfig.java`
- `src/main/java/gsurideshare_backend/security/JwtFilter.java`
- `src/main/java/gsurideshare_backend/security/JwtService.java`
- `src/main/java/gsurideshare_backend/service/CurrentUser.java`
- `src/main/resources/application.properties`
- `src/main/resources/sample-rides.sql`
- `src/test/java/gsurideshare_backend/GsurideshareBackendApplicationTests.java`
- `frontend/src/App.jsx`
- `frontend/src/main.jsx`
- `frontend/eslint.config.js`
- `frontend/README.md`

### Design diagrams

| File | Type or feature | Review status | Notes |
| --- | --- | --- | --- |
| `.mvn/wrapper/docs/GSURideShare_UMLDiagram.png` | UML class diagram | Inspected | The class boxes and relationships were visually inspectable, including User/Passenger/Driver, Ride, Vehicle, RideRequest, Payment, Rating, and MatchingService concepts. |
| `.mvn/wrapper/docs/GSURideshare_SequenceDiagram.png` | Ride search/request sequence diagram | Inspected | The diagram shows searching, displaying matches, requesting a ride, availability checking, confirmation, notification, and request receipt. |

## 5. Findings

### [F-01] Payment and rating classes shown in the class diagram are not implemented

- **Area:** Class diagram
- **Status:** Issue identified
- **Severity:** Medium
- **Evidence:** `.mvn/wrapper/docs/GSURideShare_UMLDiagram.png` shows Payment and Rating classes. No declarations for `Payment` or `Rating` appear in `src/main/java/gsurideshare_backend/model/`.
- **Observation:** The implementation has ride pricing through `Ride.pricePerSeat` and several ride/request status fields, but there is no source declaration for the Payment or Rating domain classes shown in the diagram.
- **Why it matters:** The diagram and implementation differ for these feature areas, even though the static evidence does not show whether those features were intended to be implemented in this release.
- **Recommendation:** Confirm whether Payment and Rating are required features; if they are, add corresponding model/controller/repository behavior or update the diagram to remove them. Do not infer that implementation exists from the frontend display-only settings.

### [F-02] Passenger and Driver inheritance is represented as one Role enum

- **Area:** Class diagram
- **Status:** Needs improvement
- **Severity:** Low
- **Evidence:** The class diagram shows separate Passenger and Driver classes inheriting from a person/User concept. The source defines `Role.RIDER`, `Role.DRIVER`, and `Role.ADMIN` in `src/main/java/gsurideshare_backend/model/Role.java:3`, with a single `User.role` field at `src/main/java/gsurideshare_backend/model/User.java:22-24`.
- **Observation:** The implementation uses role-based polymorphism rather than separate Passenger and Driver entity classes.
- **Why it matters:** This is a valid design alternative, but it means the diagram and code do not correspond structurally at the class level.
- **Recommendation:** Decide whether the role enum is the intended design and keep the UML updated to show association/composition to `Role`, or model separate classes consistently if the diagram is authoritative.

### [F-03] MatchingService is not implemented as a service class

- **Area:** Class diagram
- **Status:** Needs improvement
- **Severity:** Medium
- **Evidence:** `.mvn/wrapper/docs/GSURideShare_UMLDiagram.png` shows MatchingService. The implementation provides ride search directly in `src/main/java/gsurideshare_backend/controller/RideController.java:13` and `src/main/java/gsurideshare_backend/repository/RideRepository.java:4-5`, with no `MatchingService` class under `src/main/java/gsurideshare_backend/service/`.
- **Observation:** The responsibility for matching/searching rides exists, but it is distributed across the controller and repository rather than the dedicated service class from the diagram.
- **Why it matters:** The behavior can still exist, but the design's named architectural participant is not present.
- **Recommendation:** Add or clearly identify a matching service if the project requires that separation, or update the class diagram to show controller/repository search responsibilities.

### [F-04] Core ride relationships match the class diagram

- **Area:** Class diagram
- **Status:** Compliant
- **Evidence:** `Ride.driver` is a required `@ManyToOne` to `User` at `src/main/java/gsurideshare_backend/model/Ride.java:8-9`; `Ride.vehicle` is a `@ManyToOne` at `src/main/java/gsurideshare_backend/model/Ride.java:10-11`; `Vehicle.owner` is a required `@ManyToOne` to `User` at `src/main/java/gsurideshare_backend/model/Vehicle.java:8-9`; `RideRequest.ride` and `RideRequest.passenger` are required `@ManyToOne` references at `src/main/java/gsurideshare_backend/model/RideRequest.java:11-15` and `RideRequest.java:17-21`.
- **Observation:** The implementation supports the associations among users, vehicles, rides, and ride requests that appear in the class diagram.
- **Why it matters:** The domain model has a clear core implementation.
- **Recommendation:** Keep these mappings aligned with the UML and explicitly document multiplicity only where the code establishes exact cardinality.

### [F-05] Ride search and ride request follow the sequence's main entry flow

- **Area:** Sequence diagram
- **Status:** Compliant
- **Evidence:** The frontend loads rides in `frontend/src/App.jsx:169-188`, while passenger-side destination filtering occurs at `frontend/src/App.jsx:548-554`. The backend search endpoint is at `src/main/java/gsurideshare_backend/controller/RideController.java:13`, and the ride request endpoint is at `RideController.java:17`. That method creates a `PENDING` `RideRequest` from the ride and authenticated user.
- **Observation:** The sequence's search, display, and request messages have source counterparts.
- **Why it matters:** The basic ride-discovery and request flow is represented across the UI and API.
- **Recommendation:** Preserve this behavior while making the frontend use the backend destination/date/seats search parameters rather than filtering only after loading all rides.

### [F-06] Ride acceptance is implemented without the sequence's notification path

- **Area:** Sequence diagram
- **Status:** Issue identified
- **Severity:** High
- **Evidence:** The acceptance operation is implemented in `src/main/java/gsurideshare_backend/controller/RideRequestController.java:7`; it locks the ride, verifies pending status and seat availability, decreases available seats, and marks the request `ACCEPTED`. The frontend has no accept or decline call in `frontend/src/App.jsx`, and no `Notification` participant or implementation class exists in the source. The frontend only reports `"Ride request submitted! Waiting for driver approval."` at `frontend/src/App.jsx:155`.
- **Observation:** A driver can use the acceptance endpoint, but the sequence diagram's `sendNotification`, message composition, and `requestReceived` portion has no implemented caller or notification receiver in the inspected source. The frontend also has no UI for a driver to accept or decline a request.
- **Why it matters:** The confirmed ride lifecycle and notification portion shown by the sequence cannot be exercised end-to-end through the currently visible frontend.
- **Recommendation:** Add a driver request-management UI and implement the notification behavior or update the sequence diagram to match the implemented API-only acceptance flow.

### [F-07] The sequence's availability check is present, but the full response UI is incomplete

- **Area:** Sequence diagram
- **Status:** Needs improvement
- **Severity:** Medium
- **Evidence:** The frontend sends one requested seat and pickup address at `frontend/src/App.jsx:133-145`. The backend verifies open status, departure time, seat capacity, and duplicate requests at `src/main/java/gsurideshare_backend/controller/RideController.java:17`.
- **Observation:** Availability and business validation are performed by the backend, but only generic success/failure alerts are shown in the frontend at `frontend/src/App.jsx:150-155`.
- **Why it matters:** This is functionally close to the diagram, but passengers do not receive structured availability details or a complete confirmation view.
- **Recommendation:** Return or display the ride status and remaining seats in the frontend, if that detail is required by the user experience.

### [F-08] JWT parsing failures are silently ignored

- **Area:** Exception and error handling
- **Status:** Issue identified
- **Severity:** Medium
- **Evidence:** `src/main/java/gsurideshare_backend/security/JwtFilter.java:8` catches `RuntimeException` with `catch(RuntimeException ignored){}` and then continues the filter chain.
- **Observation:** Invalid, expired, or malformed JWTs are not distinguished or logged; the request proceeds without authentication.
- **Why it matters:** Authentication failures lose diagnostic information and are handled only indirectly by Spring Security's authenticated-route enforcement.
- **Recommendation:** Catch the specific JWT parsing/validation exception expected by the library, optionally return a clear 401 response, and preserve enough information for diagnosis without exposing token contents.

### [F-09] API business-rule exceptions are not centralized

- **Area:** Exception and error handling
- **Status:** Needs improvement
- **Severity:** Medium
- **Evidence:** Controllers throw `IllegalArgumentException`, `IllegalStateException`, and `NoSuchElementException` directly in `src/main/java/gsurideshare_backend/controller/AuthController.java:11-16`, `src/main/java/gsurideshare_backend/controller/RideController.java:10-19`, and `src/main/java/gsurideshare_backend/controller/RideRequestController.java:7-11`. No `@ExceptionHandler` or `@ControllerAdvice` declarations were found in the reviewed backend source.
- **Observation:** Validation annotations provide field validation, but business-rule failures do not have a project-level mapping to consistent status codes and response messages.
- **Why it matters:** Frontend callers must infer failures from HTTP status/text, and different exception types may produce inconsistent API responses.
- **Recommendation:** Add a small centralized exception handler that maps domain/business conditions to explicit 400/409/404/401/403 responses and provides concise user-facing messages.

### [F-10] Several frontend operations expose only console output

- **Area:** Exception and error handling
- **Status:** Needs improvement
- **Severity:** Low
- **Evidence:** Login failures that reach the network `catch` log only `console.error` at `frontend/src/App.jsx:45-46`. Ride-loading failures are also only written to the console at `frontend/src/App.jsx:187-188`.
- **Observation:** The login HTTP error path shows an alert, but connection and ride-loading failures do not present a clear UI message in the two inspected catch paths.
- **Why it matters:** A passenger may see no available rides or remain on the login page without understanding whether the backend is unreachable or the credentials failed.
- **Recommendation:** Add consistent user-facing connection/error messages for login and ride loading while retaining console logging for diagnosis.

### [F-11] App.jsx combines state, API calls, navigation, and every page

- **Area:** Code organization
- **Status:** Needs improvement
- **Severity:** Medium
- **Evidence:** `frontend/src/App.jsx:1-188` contains application state and login/signup/join/load API handlers; `frontend/src/App.jsx:261-520` contains settings, help, authentication, and signup page rendering; `frontend/src/App.jsx:521-575` contains passenger ride rendering and the fallback login screen.
- **Observation:** The component is responsible for the application's state, routing-like page selection, API communication, and presentation.
- **Why it matters:** A change to one screen or API flow can require editing the same large file, increasing the chance of inconsistent behavior.
- **Recommendation:** Split the UI into a few feature components (authentication, passenger, settings/help) and extract API calls into a dedicated frontend service module.

### [F-12] RideController is dense and combines several responsibilities

- **Area:** Code organization
- **Status:** Needs improvement
- **Severity:** Low
- **Evidence:** `src/main/java/gsurideshare_backend/controller/RideController.java:1-22` contains request DTO records, three repository dependencies, ride creation, search, cancellation, completion, ride requests, ownership checks, and response mapping.
- **Observation:** The class follows one package-level controller pattern, but most methods, imports, and helper logic are placed on very few lines.
- **Why it matters:** The density makes it harder for a reader to identify validation, transaction, authorization, and mapping logic.
- **Recommendation:** Format the class consistently and, for larger future growth, move repeated ride/ownership or ride-request business rules into small service classes.

### [F-13] Java names are clear and consistent; frontend functions use established camelCase

- **Area:** Naming conventions
- **Status:** Compliant
- **Evidence:** Java types use PascalCase in `User`, `Ride`, and `RideRequest`; Java methods use camelCase such as `findRide`, `owner`, and `request` in `src/main/java/gsurideshare_backend/controller/RideController.java:19-22`; constants use uppercase enum values in `src/main/java/gsurideshare_backend/model/Role.java:3`, `RideStatus.java:3`, and `RequestStatus.java:3`. React state and handlers use camelCase in `frontend/src/App.jsx:3-13` and `frontend/src/App.jsx:18-188`.
- **Observation:** No important naming violation was found across the reviewed Java and JavaScript/JSX files.
- **Why it matters:** Readability is generally preserved by consistent language conventions.
- **Recommendation:** The optional improvement of avoiding short names such as `q`, `r`, `u`, and `x` in `RideController.java` and `RideRequestController.java` is clarity-focused rather than a defect.

## 6. UML comparison

### 6.1 Class diagram

| Diagram element | Expected design | Implementation evidence | Assessment |
| --- | --- | --- | --- |
| BaseEntity / identifiers | Entity base attributes and timestamps | `src/main/java/gsurideshare_backend/model/BaseEntity.java:12-27` declares UUID identity and created/updated timestamps | Compliant |
| User | Person/account fields and profile/auth operations | `src/main/java/gsurideshare_backend/model/User.java:8-24` declares email, password hash, name, phone, and role | Compliant |
| Passenger | Passenger role/person participant | `Role.RIDER` is used in `src/main/java/gsurideshare_backend/model/Role.java:3` and `User.role` in `User.java:22-24`; no separate Passenger class | Needs improvement — role enum is a valid alternative but differs structurally |
| Driver | Driver role/person participant | `Role.DRIVER` is used in `Role.java:3`; ride creation and vehicle ownership checks use `Role.DRIVER` in `RideController.java:10` and `VehicleController.java:7` | Needs improvement — role enum is a valid alternative but differs structurally |
| Vehicle | Vehicle attributes and owner relationship | `src/main/java/gsurideshare_backend/model/Vehicle.java:8-23` declares owner and vehicle fields | Compliant |
| Ride | Ride route, seats, price, status, and participants | `src/main/java/gsurideshare_backend/model/Ride.java:7-21` declares driver, vehicle, route, seats, price, notes, and status | Compliant |
| RideRequest | Passenger request, ride, seats, pickup, message, status | `src/main/java/gsurideshare_backend/model/RideRequest.java:11-30` declares ride/passenger associations, seats, pickup, message, and status | Compliant |
| RideRequest/Ride association | A ride has requests | `RideRequest.ride` at `RideRequest.java:11-13`; repository methods find requests by ride ID at `RideRequestRepository.java:3` | Compliant |
| RideStatus / RequestStatus | Status values | `src/main/java/gsurideshare_backend/model/RideStatus.java:3` and `RequestStatus.java:3` declare enum values used in controllers | Compliant |
| MatchingService | Dedicated ride matching behavior | Search logic exists in `RideController.java:13` and `RideRepository.java:4-5`; no matching service class | Needs improvement |
| Payment | Payment entity and operations | No `Payment` Java declaration or repository/controller implementation found | Unable to verify whether the class is required by the current release; missing in implementation |
| Rating | Rating entity and operations | No `Rating` Java declaration or repository/controller implementation found | Unable to verify whether the class is required by the current release; missing in implementation |

### 6.2 Sequence diagram

#### `GSURideshare_SequenceDiagram.png` — ride search and request

| Participant or message | Expected interaction | Implementation evidence | Assessment |
| --- | --- | --- | --- |
| Student/Users | Start ride search | Passenger UI is in `frontend/src/App.jsx:521-575`; login establishes an authenticated user at `AuthController.java:16` | Compliant |
| `searchRides(String destination)` | Search available rides | Frontend loads `/api/v1/rides` at `App.jsx:169-188`; backend exposes optional search parameters at `RideController.java:13`; UI filters the destination locally at `App.jsx:548-554` | Compliant, with implementation-location difference |
| `displayMatchingRides` | Return matching ride list | Ride search response mapping is in `RideController.java:21`; React stores and maps the rides at `App.jsx:184-185` and `App.jsx:552-575` | Compliant |
| `RequestRide(int rideId)` | Submit a ride request | Frontend POST is at `App.jsx:133-155`; backend `POST /{id}/requests` is at `RideController.java:17` | Compliant |
| `checkAvailability(int rideId)` | Validate available seats | Backend checks open status, departure time, seats, and duplicate request at `RideController.java:17` | Compliant |
| `isAvailable()` | Accept or reject based on capacity | Backend returns a request or throws a state/argument exception at `RideController.java:17` | Partially compliant; no structured frontend confirmation view |
| `confirmRide()` | Confirm request/accept ride | Backend accept endpoint exists at `RideRequestController.java:7`, but no frontend caller was found | Needs improvement |
| `sendNotification(String message)` | Notify relevant participant | No notification implementation or method was found | Unable to verify; no source counterpart found |
| `compose message` and `requestReceived()` | Compose and receive notification | Frontend shows a waiting alert at `App.jsx:155`; no notification receive/compose implementation was found | Unable to verify |
| Alt/opt/loop fragments | Conditional and repeated flows | Backend contains conditional checks for status, ownership, capacity, and pending state, but the exact diagram fragments could not be matched line-for-line | Unable to verify exact fragment correspondence |

## 7. Unable to verify

- Whether Payment and Rating classes are required by the project release or should remain in the UML only.
- Exact UML multiplicities and lifecycle ownership because the diagram and static source do not establish complete runtime cardinality.
- Whether notification is delivered through an external service, browser mechanism, database polling, or generated framework behavior; no such implementation was found in the reviewed project.
- Whether all `alt`, `opt`, and `loop` fragments in the sequence diagram correspond to runtime behavior, because static source inspection cannot establish runtime control flow.
- Runtime correctness, HTTP status behavior, database operations, authentication behavior, and UI visibility; no build, test, migration, deployment, or application commands were run.

## 8. Practical next steps

1. Decide whether Payment, Rating, Passenger/Driver inheritance, MatchingService, and Notification are required features and align the UML and implementation.
2. Add a complete frontend flow for viewing, accepting, declining, and cancelling ride requests.
3. Implement project-level API error responses and replace silent JWT parsing failures with explicit validation and logging.
4. Split [frontend/src/App.jsx](frontend/src/App.jsx) into focused components and extract API calls.
5. Format [src/main/java/gsurideshare_backend/controller/RideController.java](src/main/java/gsurideshare_backend/controller/RideController.java) and consider moving reusable business rules into services if the project grows.


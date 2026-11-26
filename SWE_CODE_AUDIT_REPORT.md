# SWE Code Audit Report

> This report is based on a static review of the project files available at the time of the audit. The application was not run as part of this review. The report is intended to help identify areas for further review; it is not a course grade or a guarantee of runtime correctness.

## 1. Audit information

| Field            | Value                              |
| ---------------- | ---------------------------------- |
| Auditor          | SWE Code Auditor                   |
| Version          | 1.0.2                              |
| Project          | GSU Rideshare                      |
| Audit date       | 2026-11-26                         |
| Scope            | Full project                       |
| Main language(s) | Java; JavaScript/React; SQL        |

## 2. Summary

The project contains a Spring Boot backend, a React frontend, JPA domain models, repositories, JWT security, and SQL sample data. The core ride-request flow is substantially represented in source code: the frontend submits a ride request, and the backend validates the ride, seat count, duplicate request, and current user before creating a `RideRequest`. The UML class image shows additional domain concepts and operations, notably `Payment`, `Rating`, and profile/reporting behavior, that are not represented by current source declarations. The sequence diagram is partially reflected by the implementation because availability checking and request submission are performed, but destination search is implemented differently than the diagram's `searchRides(String destination)` call. Several error-handling and organization issues are also worth attention.

## 3. Audit status

| Area                                           | Status           | Summary |
| ---------------------------------------------- | ---------------- | ------- |
| Class diagram and implementation               | Needs improvement | Core classes and relationships are present, but the class diagram also shows domain elements and operations not implemented. |
| Sequence diagram(s) and feature implementation | Needs improvement | Ride search and request behavior are partly represented, with a clear client-side search and availability variation. |
| Naming conventions                             | Needs improvement | Java identifiers generally follow Java naming conventions, but several compressed single-letter variables reduce clarity. |
| Exception and error handling                   | Needs improvement | Validation exists, but thrown domain errors are not mapped consistently and invalid JWT exceptions are silently ignored. |
| Code organization                              | Needs improvement | Responsibilities are mostly separated into backend layers, while `RideController` and `App.jsx` combine too many feature concerns. |

## 4. Project files reviewed

### Source files

- `src/main/java/gsurideshare_backend/GsurideshareBackendApplication.java`
- All Java files under `src/main/java/gsurideshare_backend/controller`, `model`, `repository`, `security`, and `service`
- `src/main/resources/application.properties`
- `src/main/resources/sample-rides.sql`
- `src/test/java/gsurideshare_backend/GsurideshareBackendApplicationTests.java`
- `frontend/src/App.jsx`
- `README.md`
- `pom.xml`

Build, dependency, generated, target, cache, and version-control folders were excluded, as required.

### Design diagrams

| File | Type or feature | Review status | Notes |
| ---- | ---------------- | ------------- | ----- |
| [.mvn/wrapper/docs/GSURideShare_UMLDiagram.png](.mvn/wrapper/docs/GSURideShare_UMLDiagram.png) | Class diagram | Inspected | The image shows `User`, `Ride`, `Vehicle`, `RideRequest`, `Payment`, `Rating`, and supporting classes/services. Some small text is difficult to read in the available image rendering. |
| [.mvn/wrapper/docs/GSURideshare_SequenceDiagram.png](.mvn/wrapper/docs/GSURideshare_SequenceDiagram.png) | Sequence diagram — ride search/request | Inspected | The diagram shows `Student`, `Users`, `Available Rides`, and `Ride Request`, with destination search and availability checking. |

No other class or sequence diagrams were found in the project.

## 5. Findings

### [F-01] Payment and rating classes are present in the design but not in Java

- **Area:** Class diagram
- **Status:** Issue identified
- **Severity:** Medium
- **Evidence:** [.mvn/wrapper/docs/GSURideShare_UMLDiagram.png](.mvn/wrapper/docs/GSURideShare_UMLDiagram.png) shows `Payment` and `Rating` classes. The full Java source tree at `src/main/java/gsurideshare_backend/model/` declares `BaseEntity`, `User`, `Vehicle`, `Ride`, `RideRequest`, and the status/role enums, but no `Payment` or `Rating` class.
- **Observation:** The implementation has no source declarations or repositories/controllers for payment or rating behavior.
- **Why it matters:** The design and implementation do not agree on these domain concepts, and later work could treat functionality as available when no implementation exists.
- **Recommendation:** Confirm whether payment and rating are required features; either implement them consistently or update the class diagram to exclude them.

### [F-02] User profile/report operations shown in the class diagram have no implementation

- **Area:** Class diagram
- **Status:** Needs improvement
- **Severity:** Medium
- **Evidence:** [.mvn/wrapper/docs/GSURideShare_UMLDiagram.png](.mvn/wrapper/docs/GSURideShare_UMLDiagram.png) shows user operations including profile editing and reporting. The settings page only renders placeholder buttons, including `Edit Profile` at `frontend/src/App.jsx:330-334`, and `UserController` at `src/main/java/gsurideshare_backend/controller/UserController.java:3` only provides a read-only `/me` operation.
- **Observation:** A visible profile/reporting concept is not backed by a functional operation or endpoint.
- **Why it matters:** A student reviewing or testing the design could expect profile/report behavior that cannot be reached in the current implementation.
- **Recommendation:** Confirm the intended scope; implement the operations or mark them as future work in the design.

### [F-03] Ride search follows a different interaction than the sequence diagram

- **Area:** Sequence diagram
- **Status:** Needs improvement
- **Severity:** Medium
- **Evidence:** The sequence diagram shows `searchRides(String destination)` followed by `displayMatchingRides`. The React UI loads all rides with `GET /api/v1/rides` at `frontend/src/App.jsx:167-170` and filters results locally with `rides.filter` at `frontend/src/App.jsx:558-560`. The backend also exposes destination/origin/date/seats query parameters in `RideController.search` at `src/main/java/gsurideshare_backend/controller/RideController.java:13` and `RideRepository.search` at `src/main/java/gsurideshare_backend/repository/RideRepository.java:5`.
- **Observation:** The implementation can search on the backend, but the inspected frontend does not send a destination search request. It retrieves the available ride list and applies the destination filter in the browser.
- **Why it matters:** The sequence and implementation differ in responsibility and network interaction, although the end result for a small list can look similar.
- **Recommendation:** Align the frontend and sequence diagram by deciding whether search is backend-filtered or client-side and document the selected behavior in both design and code.

### [F-04] Ride-request availability and status checks are implemented but not as a separate availability participant

- **Area:** Sequence diagram
- **Status:** Compliant
- **Summary:** The sequence diagram's availability step is represented by controller logic rather than a separate participant.
- **Evidence:** The frontend posts to `/api/v1/rides/{id}/requests` at `frontend/src/App.jsx:133-145`. The backend validates open status, departure time, seat availability, duplicate requests, and self-request at `src/main/java/gsurideshare_backend/controller/RideController.java:17`, then creates and saves `RideRequest`.
- **Observation:** The implementation does not create a separate `isAvailable` method or availability service, but it performs the sequence's central checks before persisting the request.
- **Why it matters:** This is a responsibility mapping difference, not a missing core interaction.
- **Recommendation:** Keep the matching behavior and optionally document that the ride controller owns the availability checks.

### [F-05] Business-rule exceptions do not have a consistent HTTP error boundary

- **Area:** Exception and error handling
- **Status:** Needs improvement
- **Severity:** Medium
- **Evidence:** Registration and login throw `IllegalArgumentException` or `IllegalStateException` in `src/main/java/gsurideshare_backend/controller/AuthController.java:11-16`; ride operations throw the same kinds of exceptions in `src/main/java/gsurideshare_backend/controller/RideController.java:10-17`; request accept/decline/cancel throw them in `src/main/java/gsurideshare_backend/controller/RideRequestController.java:7-9`. No project `@ControllerAdvice` or `@ExceptionHandler` class appears in `src/main/java/gsurideshare_backend`.
- **Observation:** Validation annotations provide some field validation, but many rule violations are passed to Spring's general exception handling without a project-defined response format.
- **Why it matters:** Clients can receive generic or inconsistent HTTP responses instead of a predictable status and message. Static inspection cannot determine the exact runtime status returned by the framework.
- **Recommendation:** Add a focused exception-handler mapping, keeping authentication, conflict, duplicate, and validation errors distinct while preserving framework validation responses.

### [F-06] Invalid JWT data is silently ignored

- **Area:** Exception and error handling
- **Status:** Needs improvement
- **Severity:** Medium
- **Evidence:** `src/main/java/gsurideshare_backend/security/JwtFilter.java:5-8` catches `RuntimeException` and uses an empty catch block, then continues the filter chain.
- **Observation:** Invalid or expired token parsing is intentionally or accidentally indistinguishable from an unauthenticated request; the catch body provides no diagnostic information.
- **Why it matters:** It prevents a clear log or response for token failures and makes security troubleshooting harder. The security configuration may still reject protected endpoints, but static inspection does not establish the exact response returned for every malformed token.
- **Recommendation:** Preserve the unauthenticated outcome but record a safe diagnostic and/or translate invalid JWTs through a clear authentication-entry response instead of silently discarding the exception.

### [F-07] Login network errors are not reported in the UI

- **Area:** Exception and error handling
- **Status:** Needs improvement
- **Severity:** Low
- **Evidence:** The login catch block at `frontend/src/App.jsx:45-46` only logs `Error: ` to the console, while signup and ride actions show alerts at `frontend/src/App.jsx:110-112` and `frontend/src/App.jsx:157-159`.
- **Observation:** Backend connection failures during login are not visible to the user.
- **Why it matters:** The user can remain on the login page without a clear explanation.
- **Recommendation:** Add an understandable login failure alert while retaining console diagnostics.

### [F-08] Single-letter and abbreviated variables obscure some Java control flow

- **Area:** Naming conventions
- **Status:** Needs improvement
- **Severity:** Low
- **Evidence:** `AuthController` constructor and methods use `u`, `e`, `j`, and `x` at `src/main/java/gsurideshare_backend/controller/AuthController.java:8-16`; `RideController` uses `r`, `v`, `q`, `c`, `u`, `x`, and `q` at `src/main/java/gsurideshare_backend/controller/RideController.java:8-19`; `RideRequestController` uses `q` and `r` at `src/main/java/gsurideshare_backend/controller/RideRequestController.java:4-11`.
- **Observation:** Class, method, and public DTO record names use normal Java conventions, but several local variables are vague when separated from their declaration.
- **Why it matters:** Longer validation and update paths are harder to read and maintain.
- **Recommendation:** Rename these variables to descriptive names such as `user`, `vehicle`, `request`, `rideRepository`, and `ride`.

### [F-09] RideController combines ride management and ride-request workflows

- **Area:** Code organization
- **Status:** Needs improvement
- **Severity:** Medium
- **Evidence:** `src/main/java/gsurideshare_backend/controller/RideController.java:3-19` contains ride creation, search, retrieval, cancellation, completion, request creation, and request listing. `src/main/java/gsurideshare_backend/controller/RideRequestController.java:3-11` separately owns request accept, decline, and cancel operations.
- **Observation:** Ride and request responsibilities are split between two controllers, but request creation/listing remains in `RideController` while request lifecycle actions are in `RideRequestController`.
- **Why it matters:** Changes to request behavior must cross controller boundaries, and controller size and branching can grow more quickly.
- **Recommendation:** Keep ride request routes in `RideRequestController` consistently, or clearly define why request creation remains nested under `/rides/{id}/requests`.

### [F-10] The React application combines page rendering, authentication, and ride operations in one component

- **Area:** Code organization
- **Status:** Needs improvement
- **Severity:** Medium
- **Evidence:** `frontend/src/App.jsx:1-192` contains login, signup, logout, ride loading, and ride request state/logic, while the rest of `frontend/src/App.jsx:194-580` contains settings, help, passenger UI, and navigation rendering.
- **Observation:** One `App` component owns multiple pages and feature workflows.
- **Why it matters:** Independent UI changes may require navigating one large file and can introduce state interactions.
- **Recommendation:** Consider extracting authentication, ride search/request, and page components only if future maintenance warrants the added structure.

### [F-11] Test coverage is limited to a Spring context smoke test

- **Area:** Code organization
- **Status:** Needs improvement
- **Severity:** Medium
- **Evidence:** `src/test/java/gsurideshare_backend/GsurideshareBackendApplicationTests.java:7-12` contains only `contextLoads()`.
- **Observation:** No behavior tests for authentication, ride search, seat availability, request acceptance/cancellation, or ownership checks were found.
- **Why it matters:** Refactors in validation and request workflows could pass compilation while changing important behavior.
- **Recommendation:** Add focused tests around current request and authorization rules, especially seat decrement/restoration and pending-request status transitions.

## 6. UML comparison

### 6.1 Class diagram

| Diagram element | Expected design | Implementation evidence | Assessment |
| ----------------| ---------------- | ----------------------- | ---------- |
| `User` | User registration, login, profile, role, and ride/request associations | `src/main/java/gsurideshare_backend/model/User.java:10-27` stores email, password hash, name, phone, role, and inherits id/timestamps from `BaseEntity`. Auth endpoints are in `AuthController`. | Partially matched; profile editing/report operations are absent. |
| `Role` | RIDER/DRIVER/ADMIN role concept | `src/main/java/gsurideshare_backend/model/Role.java:3` defines `RIDER`, `DRIVER`, `ADMIN`. | Matched. |
| `Vehicle` | Vehicle details and owner association | `src/main/java/gsurideshare_backend/model/Vehicle.java:10-24` associates `Vehicle` with `User` through `owner`. | Matched; diagram-specific naming could not be compared precisely for every field. |
| `Ride` | Ride route, departure, seats, status, driver, vehicle | `src/main/java/gsurideshare_backend/model/Ride.java:4-12` implements these concepts and associations. | Matched. |
| `RideRequest` | Passenger request for a ride, seats, pickup, message, status | `src/main/java/gsurideshare_backend/model/RideRequest.java:11-32` implements ride/passenger associations and request fields. | Matched. |
| `RideStatus` / `RequestStatus` | Status values for rides and requests | `src/main/java/gsurideshare_backend/model/RideStatus.java:3` and `src/main/java/gsurideshare_backend/model/RequestStatus.java:3`. | Matched. |
| `Payment` | Payment entity/behavior | No Java declaration or repository/controller found. | Unable to implement / issue identified as missing. |
| `Rating` | Rating entity/behavior | No Java declaration or repository/controller found. | Unable to implement / issue identified as missing. |
| Matching/manager service concept | Matching behavior | `RideController.search` and `RideRepository.search` provide search behavior at `src/main/java/gsurideshare_backend/controller/RideController.java:13` and `src/main/java/gsurideshare_backend/repository/RideRepository.java:5`. | Partially matched; no separate diagram service name could be verified precisely. |
| User-Vehicle / Vehicle-Ride associations | Ownership and use relationships | `Vehicle.owner` and `Ride.vehicle` are JPA `@ManyToOne` references at `src/main/java/gsurideshare_backend/model/Vehicle.java:11-13` and `src/main/java/gsurideshare_backend/model/Ride.java:5-6`. | Matched as associations; exact UML cardinality beyond the source annotations was not inferred. |

### 6.2 Sequence diagram

#### GSURideshare_SequenceDiagram.png — Search and Request a Ride

| Participant or message | Expected interaction | Implementation evidence | Assessment |
| ---------------------- | -------------------- | ---------------------- | ---------- |
| Student | Search rides and request a matching ride | React passenger page is at `frontend/src/App.jsx:538-576`; request button calls `handleJoinRide`. | Matched. |
| `Users` | Student action/lookup | Login and registered user context are represented by `AuthController` and `CurrentUser`; ride request obtains `current.get()` at `src/main/java/gsurideshare_backend/controller/RideController.java:17`. | Matched. |
| `Available Rides` | Search and show matching rides | Frontend loads rides at `frontend/src/App.jsx:167-192`; backend search endpoint is at `src/main/java/gsurideshare_backend/controller/RideController.java:13`. | Partially matched due to client-side filtering. |
| `searchRides(String destination)` | Search by destination | Backend accepts `destination` at `src/main/java/gsurideshare_backend/controller/RideController.java:13`; frontend sends no destination parameter and performs local filtering at `frontend/src/App.jsx:558-560`. | Not fully matched in the inspected UI call path. |
| `displayMatchingRides` | Return matching ride data | Backend returns `View` records and React sets `rides` at `frontend/src/App.jsx:184-184` and `frontend/src/App.jsx:558-560`. | Core behavior matched. |
| `RequestRide(int rideId)` | Submit a ride request | Frontend POST is at `frontend/src/App.jsx:133-145`; backend endpoint is at `src/main/java/gsurideshare_backend/controller/RideController.java:17`. | Matched. |
| `checkAvailability(int rideId)` | Verify availability | No separate method has this name; controller checks ride status, departure, and seat count at `src/main/java/gsurideshare_backend/controller/RideController.java:17`. | Responsibility matched by behavior, but diagram method name is not. |
| `isAvailable()` | Indicate availability | No separate return/availability response exists; the controller throws for unavailable conditions or saves a pending request. | Partially matched: behavior exists, response style differs. |
| `requestSubmitted(String message)` | Return successful submission | Frontend displays a success alert at `frontend/src/App.jsx:155`; backend returns `RequestView` after saving at `src/main/java/gsurideshare_backend/controller/RideController.java:17`. | Matched. |
| `Ride Request` | Persist the request | `RideRequest` is created and saved at `src/main/java/gsurideshare_backend/controller/RideController.java:17`, with JPA fields at `src/main/java/gsurideshare_backend/model/RideRequest.java:11-32`. | Matched. |

## 7. Items that could not be verified

- Exact runtime HTTP status and response bodies for unhandled `IllegalArgumentException` and `IllegalStateException` could not be verified without running the application, as prohibited by this audit.
- Database persistence and transaction behavior could not be confirmed statically; repository operations and JPA mappings are visible, but runtime success is not established.
- Some small labels and method text in the class diagram could not be read reliably from the available image rendering.
- The exact UML scope/requirements for `Payment` and `Rating` could not be confirmed without project requirements or another design source.
- The sequence diagram's asynchronous behavior or response timing could not be verified from source alone.

## 8. Practical next steps

1. Decide and document the required scope of `Payment`, `Rating`, profile editing, and reporting.
2. Align ride search in the React client and the UML sequence diagram, and choose backend or client-side filtering consistently.
3. Add project-specific exception handling that provides predictable HTTP responses.
4. Replace silent JWT failure handling with a safe diagnostic or authentication entry response.
5. Rename vague Java variables and split large controller/component responsibilities as maintenance needs grow.
6. Add focused tests for authentication, ride search, seat availability, ownership, and request lifecycle transitions.

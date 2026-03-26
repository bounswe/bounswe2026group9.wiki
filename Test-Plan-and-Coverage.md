## Test Plan & Coverage

### Testing Strategy

Our project has three main components: a **Python/FastAPI backend**, a **React Native (JavaScript) web frontend**, and a **Kotlin Android mobile app**. Each has its own testing strategy tailored to its role.

#### Backend Testing Strategy

Our backend testing strategy is **integration-first**: all tests run against a real Supabase (PostgreSQL) database — no mocks for data access, no SQLite stubs. This ensures tests validate actual behavior including constraints, cascades, and query semantics. We mock only external side-effects (email sending, cloud storage uploads, Google OAuth callbacks) to keep tests deterministic and fast.

**Test types used:**

| Type | Purpose | Example |
|------|---------|---------|
| **Unit tests** | Isolated logic (hashing, JWT encode/decode) | `TestPassword`, `TestJWT` in `test_auth.py` |
| **API integration tests** | Full HTTP request → router → service → repository → DB round-trip | All endpoint tests (`test_events.py`, `test_discovery.py`, `test_categories.py`, `test_images.py`) |
| **Multi-step flow tests** | End-to-end user journeys spanning multiple endpoints | `TestFullAuthFlow`, `TestRefreshTokenRotation`, `TestEmailVerificationFlow` in `test_auth_integration.py` |

**Tools & infrastructure:**

- **pytest** as test runner (configured in `pyproject.toml`)
- **FastAPI TestClient** (backed by httpx) for HTTP-level testing
- **ruff** for static analysis / linting (runs before tests in CI)
- **GitHub Actions CI** (`backend-ci.yml`) — triggered on every PR touching `backend/**`: checkout → Python 3.12 → install deps → `ruff check .` → `pytest tests/ -v`
- **Autouse fixtures** for cleanup: `cleanup_test_users` deletes all rows matching test prefixes (`testuser_`, `eventtest_`, `imgtest_`, `cattest_`, `disctest_`) after each test — no stale data between runs
- **Mocking**: `unittest.mock.patch` for email sending, Supabase storage upload/delete, and Google OAuth token exchange

#### Frontend Testing Strategy (React Native Web — Planned)

The frontend will be built with **React Native for Web** using JavaScript. The testing strategy follows a **component-first** approach, validating that UI components render correctly, user interactions trigger the expected behavior, and API integration works as expected.

**Test types planned:**

| Type | Purpose | Tool |
|------|---------|------|
| **Component tests** | Individual UI components render with correct props, states, and conditional logic | Jest + React Testing Library |
| **User interaction tests** | Simulate user actions (tap, type, submit) and verify resulting UI changes | React Testing Library (`fireEvent` / `userEvent`) |
| **Navigation tests** | Screen transitions work correctly (e.g., login → discovery, event card → detail) | React Navigation testing utilities |
| **API integration tests** | API calls are made with correct parameters, responses are handled, errors are displayed | Jest with mocked `fetch` / Axios |
| **Snapshot tests** | Catch unintended UI regressions across updates | Jest snapshots |

**Tools & infrastructure (planned):**

- **Jest** as test runner and assertion library
- **React Testing Library** for component rendering and interaction simulation
- **MSW (Mock Service Worker)** for intercepting and mocking backend API calls during tests
- **ESLint** for static analysis / linting
- **GitHub Actions CI** — a `frontend-ci.yml` workflow will be added, triggered on PRs touching `frontend/**`: checkout → Node.js setup → `npm install` → `eslint` → `jest --coverage`

**Planned test coverage areas:**

| Area | What will be tested |
|------|---------------------|
| **Auth screens** | Login form validation, registration form validation, error display (wrong password, duplicate email), token storage, redirect after login, Google OAuth button |
| **Event discovery** | Event list renders from API data, search input filters results, category/temporal filter chips work, pagination (load more / infinite scroll), empty state display, guest vs. authenticated view differences |
| **Event detail** | Full detail renders for authenticated users, limited preview for guests, private event restricted view, image carousel navigation, attendance buttons (Going/Bookmark), comment submission, age restriction gate |
| **Event creation** | Multi-step form navigation, required field validation, image upload preview, category selection, location picker input, draft save vs. publish flow |
| **Profile** | Profile info renders, hosted events tab, past events tab, rating display |
| **Notifications** | Notification list renders, unread badge count, mark-as-read interaction |
| **Navigation & routing** | Deep linking, back navigation, auth guard (redirect to login for protected screens), role-based access (admin panel) |
| **Error handling** | Network error display, 404/403 screens render, retry mechanism |

#### Mobile Testing Strategy (Kotlin Android — Planned)

The Android app will be built with **Kotlin** using Jetpack Compose for UI. The testing strategy combines **unit tests** for ViewModels and repository logic with **instrumented UI tests** for screen-level validation.

**Test types planned:**

| Type | Purpose | Tool |
|------|---------|------|
| **Unit tests** | ViewModel logic, repository data mapping, input validation | JUnit 5 + MockK |
| **UI tests** | Screen rendering, user interactions, navigation | Jetpack Compose Testing + Espresso |
| **API integration tests** | Retrofit/OkHttp calls are constructed correctly, responses are parsed, errors handled | JUnit 5 with MockWebServer |
| **Navigation tests** | Screen transitions, back stack behavior, deep linking | Compose Navigation Testing |
| **Screenshot tests** | Visual regression detection across UI changes | Paparazzi or Roborazzi |

**Tools & infrastructure (planned):**

- **JUnit 5** as test runner and assertion library
- **MockK** for mocking dependencies (repositories, API clients)
- **Jetpack Compose Testing** for UI component tests (`composeTestRule`)
- **MockWebServer** (OkHttp) for intercepting and mocking backend API responses
- **Detekt** for static analysis / linting
- **GitHub Actions CI** — an `android-ci.yml` workflow will be added, triggered on PRs touching `android/**`: checkout → JDK setup → Gradle build → `detekt` → `./gradlew test` → `./gradlew connectedAndroidTest` (emulator)

**Planned test coverage areas:**

| Area | What will be tested |
|------|---------------------|
| **Auth screens** | Login form validation, registration form validation, error display from API, successful login stores token in DataStore, redirect to discovery, Google OAuth intent |
| **Event discovery** | Event list renders from ViewModel state, search input triggers API call, category/temporal filter chips update query, pagination (LazyColumn with load-more), empty state composable, guest vs. authenticated card differences |
| **Event detail** | Full detail composable renders for auth user, limited preview for guest, private event restricted view, image pager navigation, Going/Bookmark button calls, comment input submission, age gate dialog |
| **Event creation** | Multi-step form (HorizontalPager or NavHost), required field validation via ViewModel, image picker and preview, category dropdown from API, location picker (Google Maps SDK), draft save vs. publish |
| **Profile** | Profile screen renders from API, tab switching (upcoming/past events), rating bar display |
| **Notifications** | Notification list from ViewModel, unread badge, mark-as-read, Firebase push notification handling |
| **Navigation** | NavHost route transitions, auth guard (redirect to login), deep link intent resolution, back stack |
| **Offline / error** | No-network snackbar, retry button, 404/403 error screens, loading shimmer |

---

### Test Plan Coverage

#### Backend — 134 tests across 8 test files

Currently implemented and passing. Organized by feature area:

#### 1. Authentication & Authorization (38 tests)

| Area | Tests | What is validated |
|------|-------|-------------------|
| Password hashing | 3 | bcrypt hash/verify, wrong password rejection, salt randomness |
| JWT tokens | 3 | Create/decode, invalid token rejection, expiry enforcement |
| Registration | 6 | Success (201), duplicate email/username (409), validation (short password, invalid email, short username — 422) |
| Login | 5 | Success (200), wrong password (401), non-existent email (401), account lockout after 5 failures (429), deactivated account (403) |
| Token flow | 7 | `/me` with valid/invalid/missing token, refresh via cookie, token rotation (old token revoked), logout, refresh-after-logout fails |
| Email verification | 4 | Verify valid token (200), invalid token (400), resend (200), resend-when-already-verified (400) |
| Integration flows | 7 | Full register→login→me→refresh→logout flow, refresh rotation, register→verify→confirm, resend→verify, expired token |
| Google OAuth | 3 | New user created, existing user linked, deactivated user rejected |

#### 2. Event CRUD & Lifecycle (44 tests)

| Area | Tests | What is validated |
|------|-------|-------------------|
| Create event | 12 | Draft creation (201), direct-publish blocked (400), venue metadata, equipment, multiple locations, invalid datetime/category (400), duplicates (409), auth required (403), missing fields (422) |
| Get event | 6 | Full detail for auth user, limited preview for guest, private event visibility (host vs. others), 404, auto-end on read |
| Update event | 6 | Title update (200), published→updated transition, non-host forbidden (403), cancelled event blocked (400), time change after start blocked (400), auth required |
| Status transitions | 7 | draft→published without image rejected (400), draft→published with image (200), published→cancelled/ended, invalid transitions (cancelled→published, draft→cancelled — 400), non-host forbidden |
| Delete event | 5 | Delete cancelled/ended (200), delete published blocked (400), non-host forbidden (403), auth required |
| Age restriction | 3 | Underage user blocked (403), missing DOB blocked, host exempt |
| Edge cases | 5 | Updated→cancelled/ended, invalid UUID (422), past start date rejected (400), clear attendee limit |

#### 3. Event Discovery & Search (34 tests)

| Area | Tests | What is validated |
|------|-------|-------------------|
| Basic listing | 9 | 200 without auth, response shape (items/total/page/page\_size/total\_pages), published appears, draft hidden, private appears with limited info, past-end-datetime excluded, cancelled excluded, auth user gets full fields, guest vs. auth field differentiation |
| Sort order | 1 | Results sorted by `start_datetime` ascending |
| Text search | 5 | Search by title, by description, no results, case-insensitive, excludes non-matching |
| Category filter | 3 | Matching events returned, no-match returns empty, invalid UUID rejected (422) |
| Temporal filter | 5 | `upcoming`, `today`, `this_week`, far-future exclusion, invalid value rejected (422) |
| Pagination | 8 | Default (page=1, size=20), custom size, max 100, min 1, second page, total\_pages calculation, empty beyond-total, page=0 rejected |
| Combined filters | 3 | search + category, search + temporal, all filters together |

#### 4. Categories (9 tests)

| Area | Tests | What is validated |
|------|-------|-------------------|
| List | 4 | Returns predefined (≥15), sorted alphabetically, search by name, search no results |
| Create | 5 | Custom category (201), duplicate fails (409), no auth (403), empty name (422), custom hidden until approved |

#### 5. Image Management (10 tests)

| Area | Tests | What is validated |
|------|-------|-------------------|
| Upload | 7 | JPEG (201), PNG (201), invalid format rejected (400), non-host forbidden (403), max 10 limit (400), large image resized (≤2048×2048), auth required |
| Delete | 3 | Success (200), non-host forbidden (403), nonexistent (404) |

#### 6. Health Check (1 test)

| Area | Tests | What is validated |
|------|-------|-------------------|
| System | 1 | `GET /health` returns 200 with database connectivity confirmed |

#### Frontend (React Native Web) — Planned

The frontend is currently in the **design phase** with 9 HTML/CSS mockup templates completed (`design/` directory). The React Native implementation and its tests will be added as the frontend is built. Planned test coverage:

| Area | Planned Tests | What will be validated |
|------|---------------|----------------------|
| Auth screens | ~10 | Login form validation (empty fields, invalid email), registration validation (password length, matching passwords), error messages from API (409 duplicate, 401 wrong password), successful login stores token and redirects, Google OAuth button triggers flow |
| Event discovery | ~12 | Event list renders from API response, search input sends query parameter, category filter chips toggle correctly, temporal filter (upcoming/today/this\_week) sends correct params, pagination loads next page, empty state when no results, guest sees limited card info, authenticated user sees full card info |
| Event detail | ~10 | Full detail page renders all fields for auth user, limited preview for guest (no description), private event shows restricted message, image carousel navigates, Going/Bookmark buttons call correct API, comment form submits, age gate blocks underage users |
| Event creation | ~8 | Multi-step form advances/goes back, required fields show validation errors, image upload shows preview, category dropdown populates from API, location input works, draft save calls POST with `status: draft`, publish flow (draft → upload image → PATCH status) |
| Profile | ~5 | Profile info renders from API, upcoming/past event tabs switch, rating stars display correctly, edit profile form works |
| Notifications | ~4 | Notification list renders, unread count badge updates, mark-as-read calls API, empty state when no notifications |
| Navigation | ~5 | Protected routes redirect to login, back button works, deep link to event detail resolves, admin route blocked for non-admin, logout clears token and redirects |
| Error handling | ~4 | Network error shows retry option, 404 page renders, 403 page renders for private events, loading spinners display during API calls |

**Estimated total: ~58 frontend tests** once implemented.

#### Mobile (Kotlin Android) — Planned

The Android app is currently in the **planning phase**. Tests will be added alongside the Kotlin implementation. Planned test coverage:

| Area | Planned Tests | What will be validated |
|------|---------------|----------------------|
| Auth screens | ~10 | Login form validation (empty fields, invalid email), registration validation (password length, matching passwords), error messages from API (409, 401), successful login stores token in DataStore and navigates to discovery, Google OAuth intent launches |
| Event discovery | ~12 | LazyColumn renders event cards from ViewModel state, search TextField triggers API call with debounce, category/temporal filter chips update ViewModel query, pagination loads next page on scroll, empty state composable shown when no results, guest card vs. auth card field differences |
| Event detail | ~10 | Full detail screen renders all fields for auth user, limited preview for guest, private event restricted composable, HorizontalPager image carousel, Going/Bookmark buttons call ViewModel actions, comment TextField submits, age gate AlertDialog blocks underage |
| Event creation | ~8 | Multi-step form navigation (next/back), required field validation errors shown, image picker shows preview, category dropdown populated from API, map location picker works, draft save vs. publish calls correct endpoints |
| Profile | ~5 | Profile screen renders from ViewModel, tab switching (upcoming/past), rating bar renders correctly, edit profile form submits |
| Notifications | ~4 | Notification LazyColumn renders, unread badge count updates, mark-as-read calls API, empty state composable |
| Navigation | ~5 | NavHost routes resolve correctly, auth guard redirects to login, deep link intent opens event detail, back press navigates correctly, admin route blocked for non-admin |
| Offline / error | ~4 | No-network snackbar shown, retry button re-triggers API call, 404/403 error screens render, loading shimmer during API calls |

**Estimated total: ~58 mobile tests** once implemented.

---

### User Acceptance Criteria Mapping

Each MVP acceptance criterion is mapped to the specific tests that validate it:

| MVP Acceptance Criterion | Covered By | Pass? |
|--------------------------|------------|-------|
| **Users can register and log in** | `TestRegister` (6), `TestLogin` (5), `TestFullAuthFlow` (1) | ✅ |
| **JWT access + refresh token flow works** | `TestTokenFlow` (7), `TestRefreshTokenRotation` (1) | ✅ |
| **Email verification works** | `TestEmailVerification` (4), `TestEmailVerificationFlow` (3) | ✅ |
| **Google OAuth sign-in works** | `TestGoogleOAuth` (3) | ✅ |
| **Users can create events with all required fields** | `TestCreateEvent` (12) | ✅ |
| **Event images can be uploaded and deleted** | `TestUploadImage` (7), `TestDeleteImage` (3) | ✅ |
| **Events require at least one image to publish** | `test_draft_to_published_no_image_rejected`, `test_draft_to_published_with_image` | ✅ |
| **Event lifecycle (draft → published → updated → cancelled/ended)** | `TestChangeEventStatus` (7), `TestUpdatedStatusTransitions` (2) | ✅ |
| **Only host can edit/delete/change status** | `test_update_not_host_forbidden`, `test_delete_not_host`, `test_status_change_not_host` | ✅ |
| **Guest users see limited event info** | `test_get_event_guest_limited`, `test_guest_sees_limited_info_auth_sees_full` | ✅ |
| **Private events visible but restricted** | `test_get_private_event_other_user_limited`, `test_private_event_appears_with_limited_info` | ✅ |
| **Age-restricted events enforced** | `TestAgeRestriction` (3) | ✅ |
| **GET /events returns paginated published events** | `TestListEventsBasic` (9), `TestListEventsPagination` (8) | ✅ |
| **Text search across title and description** | `TestListEventsSearch` (5) | ✅ |
| **Category filter works** | `TestListEventsCategoryFilter` (3) | ✅ |
| **Temporal filter works (upcoming/today/this\_week)** | `TestListEventsTemporalFilter` (5) | ✅ |
| **Results sorted by start\_datetime** | `test_sorted_by_start_datetime` | ✅ |
| **Past-end events excluded from discovery** | `test_past_end_datetime_not_in_listing` | ✅ |
| **Category management (predefined + custom)** | `TestListCategories` (4), `TestCreateCategory` (5) | ✅ |
| **Auto-end events when time passes** | `test_get_event_auto_end` | ✅ |
| **CI pipeline runs lint + tests on every PR** | `backend-ci.yml` (ruff → pytest) | ✅ |

---

### MVP Acceptability Criteria

The MVP is acceptable from a user perspective when these scenarios work end-to-end across both backend and frontend:

#### Backend (API-level validation — currently passing)

1. **New user onboarding**: A user registers, receives a verification email, verifies their account, and logs in — receiving a JWT that authenticates all subsequent actions.

2. **Event creation flow**: An authenticated user creates a draft event with title, description, category, location, date/time, and optional venue metadata. They upload at least one image, then publish. The event appears in discovery results.

3. **Event discovery**: Any user (guest or registered) can browse `GET /events`, search by text, filter by category or time window, and paginate through results. Guests see limited fields; registered users see full details. Private events appear with restricted info. Past events are excluded.

4. **Event lifecycle management**: A host can edit their published event (status becomes "updated"), cancel it (removed from discovery), or end it. Non-hosts are blocked from all management actions.

5. **Access control enforcement**: Guests cannot create/edit/delete events. Private event details are hidden from non-hosts at the API level. Age-restricted events block underage users. Account lockout activates after repeated failed logins.

#### Frontend (UI-level validation — planned)

6. **Visual completeness**: All screens from the design mockups (auth, discovery, event detail, create event, profile, notifications, admin, errors) are implemented as React Native components and match the design system (color palette, typography, layout).

7. **Auth UI flow**: A user can fill out the registration form, see validation errors for invalid input, log in, see their profile via the navbar, and log out. Google OAuth button initiates the OAuth flow.

8. **Discovery UI flow**: A user can view the event list, type into the search bar and see filtered results, apply category/temporal filters via chips, paginate through results, and toggle between map and list views. Guest users see limited event cards; logged-in users see full cards.

9. **Event detail UI flow**: Tapping an event card navigates to the detail page showing images, description, location, host info, comments, and attendance buttons. Private events show a restricted preview. Age-restricted events show the age verification gate.

10. **Event creation UI flow**: A logged-in user can navigate to the create event form, fill out all steps (details, date/time, location, images, venue metadata), save as draft, and publish. Validation errors appear for missing required fields.

11. **Responsive layout**: All core pages (discovery, event detail, create event) render correctly on mobile screen widths without horizontal scrolling or broken layout (NFR-08).

#### Mobile (UI-level validation — planned)

12. **Android auth flow**: A user can register, see validation errors, log in, and have their token persisted in DataStore. Reopening the app restores the session. Google OAuth launches the sign-in intent.

13. **Android discovery flow**: A user can scroll through the event list (LazyColumn), search by text, apply category/temporal filter chips, and paginate. Guest users see limited event cards; logged-in users see full cards.

14. **Android event detail flow**: Tapping an event card navigates to the detail screen showing images (HorizontalPager), description, location, host info, comments, and Going/Bookmark buttons. Private events show a restricted view. Age-restricted events show a verification dialog.

15. **Android event creation flow**: A logged-in user can navigate to the create event form, complete all steps, pick images from gallery, select location on map, save as draft, and publish.

16. **Android offline handling**: When the device has no network, a snackbar or error screen is shown with a retry option. Previously loaded data remains visible where possible.

17. **Android native integration**: Push notifications (via Firebase) are received for bookmarked/going event updates. Deep links from notifications open the correct event detail screen.

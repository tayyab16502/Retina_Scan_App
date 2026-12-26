# Retina Scan

A Flutter app where a **patient** scans a retina image, gets an instant AI
result (Diabetic Retinopathy grade), sends it to a **doctor**, and the doctor
approves or rejects it. Both sides keep a history of every report.

- Package name: `retina_scan_app`
- State management / routing / DI: **GetX**
- Backend: **FastAPI** (auth, doctors, scans, AI model, review)
- Roles: `doctor`, `patient` (role based access control)

---

## 1. Rules of the project (never break these)

| Rule | Meaning |
|---|---|
| MVVM + GetX | `view` = UI only, `view_models` = logic and state, `res/services` = data and API |
| One screen = one view + one controller | To redesign a screen, edit only its `*_screen.dart` |
| No hard-coded colors | Every color lives in `res/theme/app_colors.dart`. Screens use `Theme.of(context).colorScheme` |
| No hard-coded texts | Every text lives in `res/constants/*_strings.dart` |
| Reusable components | Anything used twice goes to `res/components`. Screens only call it |
| No snackbars | Use validators (under the field) and `AppInlineMessage` (form level) |
| Responsive | Use `.sz`, `.vSpace`, `.hSpace`. No fixed heights. Bodies use `ResponsiveScrollBody` / `TabScrollBody` |
| Fields are cleared when leaving a screen | `FormControllerMixin.clearForm()` |
| Comments | Proper English only |

---

## 2. Dependencies

```bash
flutter pub add get google_fonts image_picker http shared_preferences
```

---

## 3. App flow

```
Splash -> (session valid?) -> Dashboard of the role
       -> (no session)     -> Onboarding -> Login / Sign Up
```

### Patient flow
1. **Scan tab**: take photo or pick from gallery.
2. Image is uploaded to `POST /scans/analyze`. The server saves it as a **draft** and returns the AI result at once.
3. Result card: grade, confidence, probabilities, quality warnings, heatmap switch.
4. **Send to a Doctor**: search doctor by name, ID or specialty, then write the story (symptoms) and send (`POST /scans/{id}/submit`).
5. **My Reports**: Draft / Pending / Accepted / Rejected. A draft can be sent later or deleted.

### Doctor flow
1. **Home**: stats, bell, latest pending requests.
2. **Requests**: pending reports. Open one, see image, AI result, patient story.
3. Choose an optional own grade, write a note, then **Accept** or **Reject** (reject needs a reason).
4. **Reports**: reviewed reports with filter All / Accepted / Rejected.
5. **Patients**: patients who sent reports to this doctor. Open one to see the full medical history.

---

## 4. Folder structure and what every file does

```
lib/
  main.dart                      Registers services, builds GetMaterialApp
  models/
  res/
    components/                  Reusable widgets
    constants/                   Texts and server config
    responsive/                  Responsive system
    routes/                      Route names, pages, RBAC middleware
    services/                    API, auth, data, AI
    theme/                       Colors and light/dark themes
    utils/                       Validators, formatters, mixins
  view/                          Screens (UI only)
    doctor/  patient/  shared/
  view_models/                   Controllers (logic)
    doctor/  patient/  shared/
```

### 4.1 `models/`
| File | Purpose |
|---|---|
| `user_role.dart` | Enum `doctor` / `patient` with label and icon |
| `user_model.dart` | User. `id` is `DOC-6` / `PAT-6` (prefix + server id). `apiId` gives the number for the server |
| `report_model.dart` | One scan on the server: patient, doctor, story, status, doctor note, grades, `scan` |
| `report_status.dart` | `ReportStatus` (draft, pending, accepted, rejected) and `ReportFilter` for chips |
| `scan_result_model.dart` | AI result: grade, confidence (0 to 1), probabilities, quality, image paths. Risk is derived from grade |
| `risk_level.dart` | low / moderate / high with label, icon and color |
| `notification_model.dart` | Notification item (built locally, see limitations) |
| `onboarding_model.dart` | Data of one onboarding page |
| `create_request_args.dart` | Arguments passed to the "send to doctor" screen (doctor id + scan) |

### 4.2 `res/services/` (the only place that talks to data)
| File | Purpose |
|---|---|
| `api_client.dart` | HTTP client. Adds the Bearer token, JSON and multipart, timeouts, turns every error into `ApiException` with a user-safe message. Calls `onUnauthorized` on 401. Prints `[API] status path body` in debug mode |
| `auth_service.dart` | login, register (then auto login), `/auth/me`, logout, token saved in `shared_preferences`, `restoreSession()`, holds `currentUser` |
| `data_service.dart` | Cache of reports and doctors. Loads after login, clears on logout, refreshes every 30 s. Contains `submitScan`, `reviewReport`, `deleteDraft`, queries for controllers, and local notifications |
| `scan_analysis_service.dart` | Uploads the image to `/scans/analyze` and returns a `ReportModel` |

### 4.3 `res/constants/`
| File | Purpose |
|---|---|
| `api_config.dart` | **`baseUrl`** and timeouts. Change the server address here only |
| `api_strings.dart` | Error texts, grade names, report/scan texts |
| `app_strings.dart` | Texts of auth, dashboards, profile, validators |
| `scan_strings.dart` | Texts of the scan feature |

### 4.4 `res/routes/`
| File | Purpose |
|---|---|
| `app_routes.dart` | Route names. `dashboardFor(role)` returns the dashboard route |
| `app_pages.dart` | Route to screen to controller bindings. Dashboards use `RoleMiddleware` |
| `role_middleware.dart` | RBAC: not logged in goes to login, wrong role goes to own dashboard |

### 4.5 `res/theme/`, `res/responsive/`, `res/utils/`
| File | Purpose |
|---|---|
| `app_colors.dart` | All colors (light, dark, status) |
| `app_theme.dart` | `AppTheme.light` / `AppTheme.dark`, Poppins font |
| `responsive_utils.dart` | Scale factor from the shortest screen side (design width 375, clamp 0.8 to 1.4) |
| `responsive_extensions.dart` | `16.sz`, `12.vSpace`, `8.hSpace`, `context.isLandscapeMode` |
| `responsive_wrapper.dart` | Wraps the app: updates scale, limits text scale, max content width 600 |
| `responsive_builder.dart` | Different layout for `mobile` / `tablet` / `landscape` |
| `validators.dart` | All form validators |
| `form_controller_mixin.dart` | `formKey`, `validateForm()`, `closeKeyboard()`, `clearForm()` |
| `date_formatter.dart`, `name_utils.dart` | Dates ("3h ago") and initials |

### 4.6 `res/components/` (reusable widgets)
| Group | Files |
|---|---|
| Buttons and inputs | `app_button` (primary / secondary / danger, loading), `app_text_field` (label, icon, validator, password toggle, multiline), `app_search_field`, `app_filter_chips`, `suggestion_chips` |
| Layout | `responsive_scroll_body`, `tab_scroll_body`, `app_inner_scaffold`, `app_gradient_background`, `app_shell`, `app_bottom_nav_bar`, `tab_header`, `section_title` |
| Cards and tiles | `app_card`, `stat_card`, `stat_grid`, `action_card`, `report_card`, `report_card_list`, `person_tile`, `notification_tile`, `scan_summary_tile`, `info_row`, `promo_banner` |
| Badges | `status_badge`, `risk_badge`, `role_badge`, `notification_bell`, `app_avatar` |
| Scan | `scan_image` (server path or local file), `scan_image_viewer` (original / heatmap switch), `scan_preview_card` (scanning line), `ai_result_card` |
| Feedback | `empty_state`, `app_inline_message` |
| Auth | `auth_header`, `auth_footer_link`, `app_back_button`, `role_selector`, `app_logo`, `pulse_rings`, `app_page_indicator`, `onboarding_illustration` |

### 4.7 `view/` (screens) and `view_models/` (their controllers)
| Screen file | Controller | Notes |
|---|---|---|
| `splash_screen.dart` | `splash_controller.dart` | Animation, then restores session |
| `onboarding_screen.dart` | `onboarding_controller.dart` | 3 pages, Skip, Get Started |
| `login_screen.dart` | `login_controller.dart` | Calls `AuthService.login` |
| `signup_screen.dart` | `signup_controller.dart` | Role, name, email, specialty (doctor), password |
| `forgot_password_screen.dart` | `forgot_password_controller.dart` | **Local simulation only**, backend has no endpoint |
| `verify_email_screen.dart` | `verify_email_controller.dart` | **Unused**, backend has no email verification |
| `doctor/doctor_shell_screen.dart` | `shared/main_shell_controller.dart` | Bottom nav: tabs list in this file |
| `doctor/doctor_home_screen.dart` | `doctor/doctor_home_controller.dart` | |
| `doctor/doctor_requests_screen.dart` | `doctor/doctor_requests_controller.dart` | Pending reports |
| `doctor/doctor_reports_screen.dart` | `doctor/doctor_reports_controller.dart` | Reviewed reports (uses `BaseReportsController`) |
| `doctor/doctor_patients_screen.dart` | `doctor/doctor_patients_controller.dart` | |
| `doctor/patient_history_screen.dart` | `doctor/patient_history_controller.dart` | Medical history of one patient |
| `patient/patient_shell_screen.dart` | `shared/main_shell_controller.dart` | Tabs: Home, Scan, My Reports, Profile |
| `patient/patient_home_screen.dart` | `patient/patient_home_controller.dart` | |
| `patient/patient_scan_screen.dart` | `patient/patient_scan_controller.dart` | idle, analyzing, result |
| `patient/patient_reports_screen.dart` | `patient/patient_reports_controller.dart` | |
| `patient/select_doctor_screen.dart` | `patient/select_doctor_controller.dart` | |
| `patient/create_request_screen.dart` | `patient/create_request_controller.dart` | Story and send |
| `shared/profile_screen.dart` | `shared/profile_controller.dart` | Details and logout |
| `shared/notifications_screen.dart` | `shared/notifications_controller.dart` | |
| `shared/report_detail_screen.dart` | `shared/report_detail_controller.dart` | Review form (doctor), send/delete (patient draft) |

Base controllers: `base_user_controller.dart` (user, data, auth, open notifications, open report, switch tab) and `shared/base_reports_controller.dart` (filter chips logic).

---

## 5. Backend (FastAPI) mapping

Base URL: `ApiConfig.baseUrl` (currently `http://192.168.1.88:8000`). All protected endpoints need `Authorization: Bearer <token>`.

| App action | Endpoint | Used in |
|---|---|---|
| Sign up | `POST /api/v1/auth/register` | `AuthService.register` |
| Login | `POST /api/v1/auth/login` | `AuthService.login` |
| Current user and role | `GET /api/v1/auth/me` | `AuthService` |
| Logout | `POST /api/v1/auth/logout` | `AuthService.logout` |
| Doctor list | `GET /api/v1/doctors` | `DataService.refreshDoctors` |
| AI analysis (creates a draft) | `POST /api/v1/scans/analyze` (multipart `file`, `source`, `eye`) | `ScanAnalysisService` |
| Send to doctor | `POST /api/v1/scans/{id}/submit` (`doctor_id`, `notes`) | `DataService.submitScan` |
| Reports list | `GET /api/v1/scans` | `DataService.refreshReports` |
| Report detail | `GET /api/v1/scans/{id}` | `DataService.fetchReport` |
| Images | `GET /api/v1/scans/{id}/image/{original,processed,heatmap}` | `ScanImage` (with token header) |
| Doctor decision | `POST /api/v1/scans/{id}/review` (`action`: approved/rejected, `comment`, `doctor_grade`) | `DataService.reviewReport` |
| Delete draft | `DELETE /api/v1/scans/{id}` | `DataService.deleteDraft` |

Not used: all HTML pages, `/admin/*`, `/device/ingest`.

AI grades (index 0 to 4): `No DR`, `Mild`, `Moderate`, `Severe`, `Proliferative`.
Risk: 0 is low, 1 to 2 is moderate, 3 to 4 is high.

If a screen shows wrong or empty data, run the app in debug mode and read the
`[API] status path body` line in the console. That shows the real response.

**Important:** the app only works while the server is reachable. With the server
on a laptop, the laptop must be on, running `uvicorn main:app --host 0.0.0.0 --port 8000`,
on the same Wi-Fi as the phone. For real use, deploy the server to a public host
with HTTPS and change `baseUrl`.

---

## 6. Where to change what

| I want to... | Edit only |
|---|---|
| Change server address | `res/constants/api_config.dart` |
| Change a color | `res/theme/app_colors.dart` |
| Change any text | `res/constants/*_strings.dart` |
| Redesign a screen | That screen's `*_screen.dart` |
| Change a card look everywhere | The component in `res/components` |
| Add or remove a bottom tab | `doctor_shell_screen.dart` or `patient_shell_screen.dart` (both `_items` and `_pages`, same order). If a controller jumps to a tab index, update that constant too |
| Add a new screen | 1) `x_screen.dart` 2) `x_controller.dart` 3) route in `app_routes.dart` 4) page and binding in `app_pages.dart` |
| Add a new API call | A method in `DataService` (or `AuthService`), then call it from the controller |
| Add a validator | `res/utils/validators.dart` and its message in `app_strings.dart` |
| Change AI risk rules | `ScanResultModel.riskForIndex` |
| Change refresh time | `_syncEvery` in `data_service.dart` |
| Change report status mapping | `ReportStatus.fromApi` |

---

## 7. Setup

1. Add dependencies (section 2).
2. **Android** `android/app/src/main/AndroidManifest.xml`:
   ```xml
   <uses-permission android:name="android.permission.INTERNET"/>
   <uses-permission android:name="android.permission.CAMERA"/>
   <application android:usesCleartextTraffic="true" ... >
   ```
   (`usesCleartextTraffic` is only needed while the server uses `http`. Remove it when you move to HTTPS.)
3. **iOS** `ios/Runner/Info.plist`: `NSCameraUsageDescription`, `NSPhotoLibraryUsageDescription`, and `NSAppTransportSecurity` (only for http testing).
4. Run the server, put the phone on the same Wi-Fi, allow port 8000 in the firewall.
5. Stop the app and run it again after adding any plugin (hot restart is not enough).

---

## 8. Known limitations and TODO

- **Profile edit**: not available, the backend has no `PATCH /auth/me`. The edit screen was removed from the plan. Needs a backend endpoint first.
- **Notifications**: the backend has none. The bell is built from report status and refreshed every 30 s or on tab change. No push notifications.
- **Forgot password** and **verify email** screens are not connected to any API.
- **Doctor patient search**: a doctor only finds patients who already sent him a report (no endpoint to search all patients).
- **Doctor accounts**: may need activation through the admin endpoint on the server.
- **Session and onboarding**: splash restores the saved token. Showing onboarding only once (a saved flag) is still to be implemented.
- **Medical disclaimer** on the AI result card must stay: it is an AI screening, not a diagnosis.

---


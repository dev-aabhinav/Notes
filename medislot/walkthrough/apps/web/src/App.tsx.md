# `apps/web/src/App.tsx` (rewritten in M6)

## Purpose
Every route and who may see it. (M0's placeholder page is gone; its API
status dot lives on in `components/ApiStatus.tsx`.)

## Structure
- `createBrowserRouter([...])` (React Router): real URLs (`/doctors/123`),
  back button and bookmarks work. One parent route with `element: <Layout />`;
  pages render into its `<Outlet />`.
- `only(roles, page)` wraps a page in `RequireRole`.

| Path | Page | Who |
| --- | --- | --- |
| `/`, `/login`, `/signup` | Home, Login, Signup | anyone |
| `/doctors`, `/doctors/:id` | DoctorSearch, DoctorDetail | anyone (booking needs patient) |
| `/lab` | ConcurrencyLab | page for anyone, running needs login |
| `/appointments` | Appointments | patient |
| `/doctor`, `/doctor/schedule`, `/doctor/leave` | DoctorDay, WeeklySchedule, Leave | doctor |
| `/admin`, `/admin/doctors`, `/admin/jobs` | ClinicOverview, Doctors, FailedJobs | clinic_admin |
| `*` | NotFound | anyone |

- `<AuthProvider>` wraps `<RouterProvider>` so every page can `useAuth()`.

## Production note (M8)
A single-page app has one `index.html`; the host must serve it for every path
(so `/doctors/123` refreshes fine) and forward `/api/*` to the API.

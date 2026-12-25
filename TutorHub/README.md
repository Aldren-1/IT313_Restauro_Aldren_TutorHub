# TutorHub

TutorHub is a peer tutoring app for our campus where students can find, book, and check in to tutoring sessions.

## What the app does

- Create an account, log in, and log out. You stay logged in even after closing the app.
- Browse tutoring sessions and search by subject or tutor. You can also filter by category, and your filter is still there when you reopen the app.
- Open a session to see its schedule, room, and seats.
- Book a session with your student ID and a topic. If it overlaps with a session you already booked, the form warns you first.
- Check in once you are within 200 meters of the room.
- Set a reminder for a session, and cancel it if you change your mind.
- See your bookings grouped by day, and cancel one if needed.
- Choose or take a profile photo.

## Tools I used

| Tool | What it does here |
|---|---|
| Expo + TypeScript | The app itself, with strict type checking |
| React Navigation | Login stack, bottom tabs, details screen, and the booking modal |
| Supabase | Database, sign-in, and Row Level Security |
| TanStack Query | Loads and caches sessions and bookings, and handles booking as a mutation |
| Zustand | Stores the filter and profile photo, saved with AsyncStorage |
| AsyncStorage | Keeps the login session and saved data on the phone |
| expo-image-picker, expo-location, expo-notifications | Profile photo, check-in distance, reminders |
| Jest + React Native Testing Library | Unit, component, and screen tests |
| EAS Build | Builds the installable Android preview APK |

I used React Navigation with `App.tsx` for the whole app.

## Navigation

- **Auth stack:** `Login`, `Register`
- **Tabs:** `Sessions`, `My Bookings`, `Profile`
- **Root stack:** `Tabs`, `SessionDetails { sessionId: number }`, `BookSession { sessionId: number }` (opens as a modal)

The app switches between the auth stack and the main app depending on whether someone is logged in.

## Where the state lives

- **Sessions and bookings:** TanStack Query, because they come from the server and need caching and refreshing.
- **Filter text and category:** Zustand with persist, so the filter survives a restart.
- **Profile photo:** Zustand with persist, because it only needs to be remembered on this phone.
- **Login session:** `AuthContext`, since many screens need to know who is logged in.
- **Form text:** local `useState` inside each form.

## Conflict rule

Two sessions conflict when they are on the same day and one starts before the other ends and ends after the other starts. Sessions that only touch, like 13:00–14:30 and 14:30–16:00, do not conflict. The logic is a pure function, `hasConflict`, in `src/utils/hasConflict.ts`, and it has unit tests.

## My enhancement

My Bookings is a `SectionList` grouped by weekday, so it is easier to see what is coming up each day. I also added a GitHub Actions workflow that runs the type check and tests on every push.

## Run the app

```bash
npm install
cp .env.example .env    
npx expo start



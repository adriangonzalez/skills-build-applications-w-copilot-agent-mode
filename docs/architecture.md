# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: Keep React views thin and route-based. Use the shared API client for every `/api` request, render loading and error states accessibly, and render capability-specific success and empty states.
- Logic tier decision: Keep HTTP concerns in Express routes and domain behavior in explicit service functions. Return deliberate 4xx responses for invalid input and preserve existing API response shapes.
- Data tier decision: Put required-field and relationship constraints in Mongoose schemas. Seed stable demo records with upserts, retain unrelated records, and reconcile demo team membership so repeated seeds remain idempotent.
- Activity tracking approach: Validate the submitted IDs and existing references before casting or creating an activity. Store `user`, `team`, `type`, `minutes`, computed `points`, and `occurredAt`; reject malformed or missing references with a 4xx response.
- Team management approach: Require a team name and mascot, default `members` to an empty array, and validate submitted member IDs through Mongoose. Return the team in the established `team`/`teams` response shapes.
- Leaderboard approach: Aggregate activity points by team, sort highest total first, and return 1-based ranks with `teamName`, `totalPoints`, and `rank`.
- Workout suggestions approach: Find the matching seeded user by email, derive a focus from the user's fitness goal or recent activity type, and return matching workout suggestions with a reason that explains the recommendation. Return a deliberate 4xx for an unknown email.

## Test plan

Record the commands you run and what each failure means.

- Data tier: `npm run test:data --prefix octofit-tracker/backend`
  - Verifies Mongoose required fields, team member defaults, and idempotent seed behavior. Failures indicate missing schema constraints or unsafe seed reconciliation.
- API tier: `npm run test:api --prefix octofit-tracker/backend`
  - Verifies activity and team operations, deliberate 4xx responses, leaderboard ordering, and personalized workout suggestions. Failures indicate incomplete routes/services or incorrect business behavior.
- Presentation tier: `npm test --prefix octofit-tracker/frontend`
  - Verifies API requests and accessible loading, success, empty, and error states across all four React routes.
- Backend build: `npm run build --prefix octofit-tracker/backend`
  - Verifies the backend TypeScript implementation has no type or compilation errors.
- Frontend build: `npm run build --prefix octofit-tracker/frontend`
  - Verifies the React and Vite implementation type-checks and produces a deployable frontend bundle.

Run the data suite before the API suite, then the frontend suite, and finish with both build commands. Add focused tests only for behavior introduced or changed during implementation.

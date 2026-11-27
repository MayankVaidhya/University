# BusTrack Command

Campus bus tracking and transport administration built with Next.js and MongoDB. Admin, student, and driver accounts share one `users` collection and are distinguished by the `role` field. Bus, route, assignment, session, ride, and GPS records are stored in their own collections.

## Local setup

1. Install dependencies with `npm install`.
2. Make sure a MongoDB server is running locally, or create a MongoDB Atlas database.
3. Copy `.env.example` to `.env.local` (PowerShell: `Copy-Item .env.example .env.local`).
4. Set `MONGODB_URI` to the local connection string or your Atlas connection string, and set `MONGODB_DB` to the database name you want to use.
5. Fill in `ADMIN_USERNAME`, `ADMIN_EMAIL`, `ADMIN_FULL_NAME`, and `ADMIN_PASSWORD` in `.env.local`.
6. Initialize indexes and the first admin account with `npm run db:setup`.
7. Start Next.js with `npm run dev` and open `http://localhost:3000`.

The default local URI is `mongodb://127.0.0.1:27017`. The MongoDB database and collections are created automatically when setup runs. `.env.local` is ignored by Git; keep database credentials there.

## First admin sign in

Open `/admin` and sign in with the username (or email) and password from `.env.local`.

The setup command creates the `users` collection and role-specific indexes, then stores the initial admin (`role: "admin"`) with a scrypt password hash. It creates the account once and leaves an existing matching admin unchanged; a username or email conflict with another account stops setup with an error. Existing accounts in the old `admins`, `students`, and `drivers` collections are copied to `users` with their original IDs and matching roles. The legacy collections are left untouched. Admins can add other admin accounts and manage students, drivers, buses, routes, and driver assignments from `/dashboard`.

Student accounts use roll number and an admin-set password. Drivers sign in with their I-card number. A driver must have a bus and route assignment before starting a ride. While a ride is active, the driver's phone shares GPS coordinates to MongoDB and students can track the bus from `/tracking`.

## Live maps without Google billing

The driver and student tracking views use MapLibre GL JS with OpenFreeMap's OpenStreetMap-based vector map. The public map requires no API key, account, or Google billing setup. Saved route stops are resolved through Photon and connected along real roads with OSRM; resolved coordinates and route geometry are cached on each route document in MongoDB. MapLibre displays the required map attribution, and the map UI credits OpenFreeMap, Photon, and OSRM.

Set `MAP_SEARCH_CONTEXT` in `.env.local` only if the campus is not in Gwalior; it helps resolve short/local stop names. Use specific stop names in Fleet Setup if a place cannot be found. Photon and the public OSRM demo server are community services with fair-use restrictions and no uptime guarantee. OpenFreeMap's public instance is free and requires no API key, but does not provide a service-level agreement. This setup is suitable for development and a small campus fleet; for a high-traffic production service, host the map and routing stack or choose a provider with a service agreement. Phone GPS works on `localhost` during development and requires HTTPS on deployed websites. Drivers must allow location permission and keep the ride page open.

For production, use a persistent MongoDB deployment, configure its network access and credentials, serve the app over HTTPS, and replace the initial administrator password before exposing the app.

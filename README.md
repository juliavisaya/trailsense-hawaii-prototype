# TrailSense Hawaiʻi Prototype

Clickable UX prototype for TrailSense Hawaiʻi, a pre-hike decision flow that helps a hiker decide whether a Hawaiʻi trail is safe, legal, and realistic to hike today.

This is a frontend prototype. It uses hardcoded sample trail data and deterministic client-side risk logic. It does not use live weather, GPS, accounts, emergency services, or a backend database.

## How to Run From the Zip

1. Download `TrailSense-Hawaii-prototype.zip` from this repository.
2. Unzip the file.
3. Open Terminal.
4. Go into the unzipped project folder, the folder that contains `package.json`.

```bash
cd path/to/TrailSense-Hawaii-prototype
```

5. Install dependencies.

```bash
npm install
```

6. Start the local development server.

```bash
npm run dev
```

7. Open the local URL printed by Vite, usually:

```text
http://localhost:5173/
```

If that port is already busy, Vite may print a different local URL. Use the URL shown in Terminal.

## Build Check

To confirm the app builds:

```bash
npm run build
```

## Notes

- Requires Node.js and npm.
- Photos are loaded from remote image URLs, so the prototype needs internet access for images to appear.
- Safety recommendations are prototype logic only, not official trail guidance.

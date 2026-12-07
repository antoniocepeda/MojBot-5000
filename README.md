# MojBot 5000

Website, setup flow, and ops panel for MojBot, a programmable robot dog sidekick.

This repo is the product and backend layer. Two other repos cover the robot itself and the live runtime:

- [MojBot-5000-firmware](https://github.com/antoniocepeda/MojBot-5000-firmware) is the ESP32 firmware that runs on the dog. The current hardware target is the esp-hi board.
- [MojBot-5000-runtime](https://github.com/antoniocepeda/MojBot-5000-runtime) is the runtime service for OTA, WebSocket sessions, and voice pipeline experiments.

## What it does

After the robot is on Wi-Fi, a parent opens the `/start` page, enters the printed setup code, and enters a kid's name. Cloud Functions validate the code, store the name on the matching robot record in Firestore, and mark the robot as claimed. The robot can then fetch that config with a GET request, identifying itself by MAC address (`?mac=` or a `Device-Id` header).

The `/ops` panel is a separate Firebase Auth view for managing the bot fleet (list, create, update, and delete bot records).

## Stack

- Vite and vanilla JavaScript in `web/`
- Firebase Hosting, Firebase Auth, Firestore, and Cloud Functions (TypeScript, Node 20)
- Firebase project ID `mojbot-5000`

Hosting rewrites `/start` to the setup app and `/ops` to the ops panel. Built files go to `web/dist`.

## How to run

Install dependencies at the repo root and in `functions/`:

```bash
npm install
cd functions && npm install && cd ..
```

Start the Vite dev server for the website:

```bash
npm run dev
```

That serves the setup app from the `web/` folder. On localhost, the setup app calls Cloud Functions at the Functions emulator URL (`http://127.0.0.1:5001/mojbot-5000/us-central1`).

Run the Functions emulator (this also compiles the TypeScript):

```bash
cd functions
npm run serve
```

`firebase.json` maps local emulator ports to Auth 9099, Firestore 8085, Functions 5001, and Hosting 5005. In local ops, Firebase Auth uses the Auth emulator.

Build the hosting bundle:

```bash
npm run build
```

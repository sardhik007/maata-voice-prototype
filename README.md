# Maata — voice-first civic complaint demo

Maata is a small voice-first prototype for helping residents describe a public-service problem in their language, add a location, review a complaint, and see a demo confirmation.

## Run it

You need Docker Desktop with Docker Compose and an internet connection for the first image download.

```sh
docker compose up --build
```

Then open **http://localhost:8080** in Chrome or Edge and allow microphone access. Press Ctrl+C to stop the app; run `docker compose down` to remove the container.

## Try the demo

1. Choose Telugu, Hindi, or English. The interface and speech language follow the selection.
2. Tap the microphone, speak the complaint, then tap Stop listening.
3. Tap **Say location**, speak the area, then stop listening.
4. Create and review the summary, listen to it, and submit the demo.

## What this prototype does

- Uses the browser's speech recognition and speech playback features.
- Changes the interface language when Telugu or Hindi is selected.
- Categorizes a few sample civic issues using simple keyword matching.
- Shows a generated sample reference number after confirmation.
- Clears the complaint and location from the page after the demo submission.

## Limits and dependencies

- This is a prototype only. It does not send complaints to a government department, store reports, or provide real status updates.
- Speech recognition depends on browser support, microphone permission, internet access, and the browser's speech service. If it is unavailable, use Windows voice typing (Win+H) in the focused text box.
- Issue categorization is a simple demo rule and is not an AI classifier.
- This project has no backend and needs no environment variables, API keys, or other secrets.
- For a real launch, Maata would need an agreed connection to the relevant municipal complaint system and a plan for consent, privacy, security, support, and status updates.


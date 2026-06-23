# Thief Detection Alarm

A Next.js 14 webcam app that uses TensorFlow.js and COCO-SSD to detect people in real time and draw bounding boxes over the camera feed. When a person is detected, it plays an alarm sound from `public/pols-aagyi-pols.mp3`.

## Tech Stack

- Next.js 14
- React 18
- TensorFlow.js
- `@tensorflow-models/coco-ssd`
- `react-webcam`
- Tailwind CSS

## Features

- Live webcam preview in the browser
- Real-time object detection
- Highlighting for detected people vs. other objects
- Audio alert when a person is detected

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Run the app

```bash
npm run dev
```

Open the local development URL shown in the terminal, usually `http://localhost:3000`.

### 3. Build for production

```bash
npm run build
npm run start
```

## Project Structure

- `app/` - Next.js app router files and global styles
- `components/object-detection.js` - webcam, model loading, and detection loop
- `utils/render-predictions.js` - canvas drawing for bounding boxes and labels
- `public/` - static assets, including the alert audio

## Environment and Secret Check

I checked the current source tree for environment-variable usage and secret-like values.

- No `.env` file is present in the repository right now.
- No `process.env` or `NEXT_PUBLIC_` usage was found in the app source.
- `.gitignore` already excludes local env files with `.env*.local`.

If you add environment-specific values later, keep them in a local `.env.local` file and do not commit that file.

## Notes

- The app relies on webcam access, so the browser will ask for camera permission.
- The model is loaded directly in the browser, so no backend API keys are required for the current setup.

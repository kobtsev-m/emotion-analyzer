# Emotion Analyzer

Real-time emotion recognition from a webcam, running entirely in the browser.

**Live demo:** https://kobtsev-m.github.io/Emotion-Analyzer

## How it works
1. OpenCV.js (Haar cascade) finds the face in each webcam frame
2. The face crop is preprocessed and passed to an ONNX model in the browser (onnxjs / ONNX Runtime Web)
3. Two model generations are included:
   - **v1** classifies the emotion directly
   - **v2** predicts 8 facial features (raised or frowned eyebrows, squinting eyes, smiling, sad or open mouth…), and a rule layer maps them to 8 emotions: anger, contempt, happiness, fear, disgust, surprise, neutral, sadness

## Stack
React, TypeScript, MUI, OpenCV.js, ONNX (onnxjs), react-webcam

## Run locally
```bash
yarn install
yarn start
```

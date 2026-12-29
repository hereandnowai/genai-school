# Voice-Based Interaction Setup Guide

## 1. Overview
The application uses a combination of Speech-to-Text (STT) and Text-to-Speech (TTS) to create a conversational learning experience.

## 2. Speech-to-Text (STT)
### Option A: Web Speech API (Free, Browser-native)
- **Pros:** No cost, low latency.
- **Cons:** Limited language support, browser-dependent.
- **Implementation:** Use `window.SpeechRecognition`.

### Option B: OpenAI Whisper (Paid, High Accuracy)
- **Pros:** Extremely accurate, supports many languages.
- **Cons:** Higher latency, requires API calls.
- **Implementation:** Record audio in React, send to Node.js, call OpenAI Whisper API.

## 3. Text-to-Speech (TTS)
### Option A: OpenAI TTS
- **Pros:** Natural sounding voices, easy integration.
- **Implementation:** Send text to OpenAI TTS API, receive audio stream.

### Option B: ElevenLabs
- **Pros:** Best-in-class voice quality, voice cloning.
- **Implementation:** Use ElevenLabs SDK/API.

## 4. Implementation Steps
1. **Microphone Access:** Request user permission in React.
2. **Audio Recording:** Use `MediaRecorder` API to capture audio chunks.
3. **Backend Processing:**
   - Receive audio file.
   - Transcribe using Whisper.
   - Send transcription to GPT-4o with track-specific context.
   - Convert GPT-4o response to audio using TTS.
4. **Frontend Playback:** Play the returned audio stream and display the text transcription.

## 5. Tailoring Content to User Levels
- **No-Code:** Use simple language, avoid jargon, focus on "how to use".
- **Low-Code:** Use logical terms (if/then), focus on "how to connect".
- **Pro-Code:** Use technical terms (API, JSON, Vector), focus on "how to build".

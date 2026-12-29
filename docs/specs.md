# Technical Specifications: GenAI Voice-Based Teaching Application

## 1. Tech Stack
- **Frontend:** React.js (with Tailwind CSS for styling).
- **Backend:** Node.js (Express.js).
- **Database:** PostgreSQL (using Prisma ORM).
- **Voice Processing:** 
  - Speech-to-Text (STT): OpenAI Whisper API or Web Speech API.
  - Text-to-Speech (TTS): OpenAI TTS or ElevenLabs API.
- **AI Engine:** OpenAI GPT-4o for conversational logic and content generation.
- **Authentication:** Auth0 or Firebase Auth.
- **Hosting:** Vercel (Frontend), Heroku/AWS (Backend), Supabase (Database).

## 2. System Architecture
### Frontend
- Single Page Application (SPA) built with React.
- State management using React Context or Redux Toolkit.
- Voice interface component for handling audio input/output.

### Backend
- RESTful API built with Express.js.
- Middleware for authentication and error handling.
- Integration with AI services (OpenAI, ElevenLabs).

### Database Schema (High-Level)
- **Users:** id, email, name, track_id, progress.
- **Tracks:** id, name, description.
- **Modules:** id, track_id, title, content.
- **Lessons:** id, module_id, title, content, voice_script.
- **UserProgress:** id, user_id, lesson_id, status (completed/in-progress).

## 3. Voice Interaction Flow
1. User clicks "Start Voice Lesson".
2. Frontend captures audio via microphone.
3. Audio is sent to STT service (Whisper).
4. Transcribed text is sent to Backend.
5. Backend sends text + context to GPT-4o.
6. GPT-4o generates a response.
7. Response text is sent to TTS service.
8. Audio file/stream is returned to Frontend and played to the user.

## 4. Security & Compliance
- Data encryption at rest and in transit.
- GDPR/CCPA compliance for user data.
- Secure API key management (Environment variables).

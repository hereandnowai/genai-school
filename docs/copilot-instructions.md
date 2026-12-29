# GitHub Copilot Instructions: GenAI Teaching App

## Project Context
You are assisting in building a voice-based Generative AI teaching application. The stack is React, Node.js, and PostgreSQL.

## Coding Standards
- **Frontend:** Use functional components with Hooks. Prefer Tailwind CSS for styling.
- **Backend:** Use Express.js with async/await. Use Prisma for database operations.
- **Voice:** Use the `VoiceInterface` component for all audio-related tasks.
- **AI:** All AI logic should reside in the backend to protect API keys.

## Specific Instructions
- When generating React components, ensure they are accessible (ARIA labels).
- When writing Prisma schemas, include relations between Users, Tracks, and Lessons.
- For voice interactions, ensure there is a visual indicator (e.g., a pulsing mic icon) when the app is listening.
- Tailor content generation prompts to the user's track (No-Code, Low-Code, Pro-Code).

## Prompting Examples
- "Create a React component for a voice-activated lesson card."
- "Write a Node.js route to handle audio transcription using Whisper."
- "Generate a Prisma schema for tracking user progress across three tracks."

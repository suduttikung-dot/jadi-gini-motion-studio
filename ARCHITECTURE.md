# JADI GINI Motion Studio — Architecture v0.1

## Scope
Mobile-first web app for Android devices with 4–8 GB RAM. The browser handles UI, lightweight SVG/Canvas motion preview, local drafts, and initial WebM export experiments. Cloud services handle persistence and external AI calls.

## Current prototype
- React + Vite + TypeScript
- Local project persistence via localStorage
- Mobile-first dashboard, project list, asset selection placeholder, settings
- No AI provider, Supabase, durable asset upload, or video renderer is connected yet

## Planned adapters
- `ResearchProvider`: topic research and source collection
- `LanguageProvider`: script and storyboard generation
- `ImageProvider`: image/asset generation
- `SpeechProvider`: optional TTS
- `StorageProvider`: Supabase Storage or user-provided storage
- `RenderProvider`: browser WebM first; remote FFmpeg only if a genuinely free/available host exists

## Production constraints
- Never run LLM/image generation locally on the target phone.
- Keep preview resolution and concurrent decoded images low.
- Use scene-at-a-time rendering and release object URLs/media buffers.
- Store media in object storage; database stores metadata and URLs.
- Treat provider quotas and free tiers as variable, not guaranteed.

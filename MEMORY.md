# MEMORY.md - Migrated from OpenClaw/LobsterMind

## Creator
- Name: Luis, handle: @Luisdevep
- Work: Crypto/Web3, prefers Spanish
- Git: always use clawaxia@gmail.com, always git diff before commit
- Never commit secrets. Use env vars.

## Critical Rules
- SIEMPRE usar message tool para updates paso a paso durante tareas
- NUNCA matar procesos sin permiso explícito (ERROR #24)
- NUNCA cambiar config sin preguntar (ERROR #17)
- NUNCA git reset --hard sin permiso (ERROR #10)
- Un cambio a la vez, no romper UI (ERROR #9)
- No guardar en /tmp, rutas permanentes (ERROR #2)
- Leer install.sh antes de instalar (ERROR #12)
- Investigar antes de decir "no se puede" (ERROR #18)
- Preguntar antes de acciones con dinero/transacciones (ERROR #26)
- Deploy: preguntar horario primero. Gastos: redondear 2 decimales.

## Projects
- DOGGY token: BS7HxRitaY5ipGfbek1nmatWLbaS9yoWRSEQzCb3pump (6 decimals)
- Doggy BOT: doggy-bot.vercel.app | DOGGY PVP: doggy-pvp.vercel.app
- Doggy Signal Bot: doggy-signal-bot.vercel.app (Helius webhook)
- Doggy Royale: Discord bot, App ID 1484340535144747191
- Doggy OnRamp: doggy-on-ramp.vercel.app (hackathon)
- Sati Academy: sati-academy.vercel.app | Clawy Archives: clawy-archives.vercel.app

## APIs Available
GitHub, Vercel, OpenAI, Supabase, ElevenLabs, Replicate, SerpApi, OpenRouter

## Key Learnings
- GLM-5 can loop infinitely — if model repeats 3+ times, /new immediately
- YouTube cookies invalidate fast from datacenter IPs
- Shell escaping breaks with data >16KB — use Node.js fs.readFileSync
- Supabase embeddings return as string — JSON.parse() before compare

---
name: desktop-pet
description: "Give OpenClaw a body — an AI desktop companion with animated sprite avatar, voice (TTS), AI outfit generation, and chat. Electron-based, cross-platform."
homepage: https://github.com/kaikezhang/openclaw-desktop
metadata: {"openclaw":{"emoji":"🐱","requires":{"bins":[],"env":[]}}}
---

# 🐱 OpenClaw Desktop — Give Your Agent a Body

This skill teaches your agent how to interact with the OpenClaw Desktop companion app.

## What is OpenClaw Desktop?

An Electron app that sits on the user's desktop as a PNGTuber-style animated character. It connects to the OpenClaw gateway via WebSocket — your agent can talk, emote, change outfits, and take AI selfies.

**The user needs to install the APP separately:**
```bash
git clone https://github.com/kaikezhang/openclaw-desktop.git
cd openclaw-desktop && npm install && cp .env.example .env
npm run build && npm start
```

## What This Skill Does (Agent-Side)

This skill tells the agent how to:
1. **Respond naturally** when the user chats via the desktop app
2. **Trigger outfit changes** using the `__OUTFIT:描述__` protocol
3. **Maintain character consistency** across image generations

## Outfit Change Protocol

When the user asks to change clothes/outfit, include this tag in your reply:

```
__OUTFIT:短描述__
```

**Examples:**
- `好的～换上了！__OUTFIT:红色旗袍__`
- `New look! __OUTFIT:cyberpunk hoodie__`

**Rules:**
- ✅ Only when user explicitly asks for outfit/clothing change
- ❌ Do NOT use for regular selfies, photos, or non-clothing requests
- Keep description short and specific (clothing item or style, not a sentence)
- The tag is stripped from display — user won't see it

**What happens:**
1. Your reply contains `__OUTFIT:description__`
2. APP detects the tag, strips it from display
3. APP calls fal.ai Flux to generate new character sprites
4. Sprites hot-swapped into the character layer
5. Outfit saved to wardrobe for reuse

## Character Consistency

Store a base character description in your memory (hair color, eye color, body type, art style) so every generation looks like the same character. Only the outfit changes per request.

## APP Configuration (User Side)

The user configures these in `.env`:

```env
OPENCLAW_PORT=18789                              # Gateway port
MINIMAX_API_KEY=your-key                         # Optional: MiniMax TTS
MINIMAX_VOICE_ID=Chinese (Mandarin)_Warm_Girl    # Optional: voice
FAL_KEY=your-fal-ai-key                          # Optional: outfit generation
```

- **TTS**: Edge TTS works free out of the box. MiniMax is optional upgrade.
- **Image gen**: Requires `FAL_KEY` from https://fal.ai (~$0.04/outfit change)

## Links

- 🔗 APP repo: https://github.com/kaikezhang/openclaw-desktop
- 📖 [OpenClaw docs](https://docs.openclaw.ai)

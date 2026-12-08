---
name: elegiac-generate
description: Generate one-off images, videos, image-to-video animations, audio (speech, music, SFX), and 3D models (generate, rig, animate) with Elegiac; list models/assets/productions; quote credits; poll jobs. Use for any one-off Elegiac generation, model or asset lookup, credit quote, or job status check.
argument-hint: "[prompt or command]"
references:
  - model-catalog.md
  - prompt-patterns.md
  - elegiac-conventions.md
  - elegiac-cli.md
---

# Elegiac Generate

When choosing a model, consult `references/model-catalog.md`; when a result misses, `references/prompt-patterns.md` has the fix ladder. Before any spend or mutating call, apply the Spending, Permissions, and Defaults rules in `references/elegiac-conventions.md`.

## Core Rules

- Generate only when the user explicitly asks for a new image, video, animation, audio clip, or variation.
- Use the Elegiac MCP tools. If no Elegiac MCP tool is exposed in the current chat, fail closed: stop and tell the user to reconnect/authenticate the Elegiac MCP server and start a new chat.
- Mode routing: stills, style frames, and posters → image; text-to-video with no source image → video; a starting image → animate; speech, music, and sound effects → audio (audio bills as video credits).
- Quality controls are provider-specific (fast/pro endpoints, `qualityTier`, `veoQualityMode`, resolution-backed tiers) — call `get_model_schema` before passing a model-specific quality or tier param you are not certain about, and `list_models` when the user names a model, mode, or setting you don't recognize.
- Preserve requested aspect ratio, resolution, quality, duration, audio setting, production id, and source image URL exactly unless the server rejects them.
- List params (`referenceImageUrls`, `castMemberIds`, `assetIds`, …) are JSON arrays: send real arrays, never a quoted or comma-joined string (see conventions, List parameters). Read `billing` and `registration` off every job and stop polling when `requiresAction` is true.
- Speech (`elevenlabs-v3`, `elevenlabs-v4`, `gemini-3-1-flash-tts`): `elevenlabs-v3` stays the default and the only ElevenLabs dialogue model; `elevenlabs-v4` is single-voice with `qualityTier` `standard` (default) or `turbo` (half price) — use it only when the user names V4. Pass `trailingSilenceMs` (default 300, up to 2000) rather than a trailing `...` when a read clips its last word.
- Never expose or ask the user to paste permission grant tokens — approval retry is tokenless when the request is unchanged.

## 3D models

- Only when the user asks for a 3D model, rig or 3D animation. These are their own tools, not `list_models` entries: `generate_3d_model` (Tripo H3.5; `prompt`, one image via `assetId`/`imageUrl`, or `views` with a front plus at least one other side), `rig_3d_character` (Meshy rigging; Walk and Run included) and `animate_3d_character` (Hunyuan Motion; one take per call). All bill as video credits; quote with `quote_generation` `{ operation: "model3d", model3dTool, ...the tool's params }`.
- Pass `kind: "character"` for anything that will be rigged; an `object` cannot be rigged later. Before rigging, look at the poster: if the character faces sideways or away, pass `facingYawDegrees` (0/90/180/270).
- Each job takes minutes: call `wait_for_job` repeatedly (25 s at a time) and never start a second job for the same request. Take the next tool's `assetId` from `result.model3d.assetId`.
- An animation is saved with status `needs-bake`; it is fitted to the character, free, the next time the user opens it in the 3D Studio. Say so; do not retry. `get_3d_model` lists files and clips; `list_assets` with `mediaType: "model3d"` finds 3D items.

## MCP Read Behavior

- For "list models", call the Elegiac MCP `list_models` tool directly.
- For camera framings ("what framings are there", "give me a two-shot framing"), call `list_framings` — no arguments for the per-group summary, then `{ group: "<id>" }` or `{ query: "<text>" }`. Pick one framing string per shot; it is guidance for reframing a prompt, not a generation parameter.
- To reframe shot prompts against their references (the web app's Enhance With Framing), call `enhance_prompt` with `shots[]` + shared `referenceImageUrls` (a flat per-shot price at the user's tier, one approval), `wait_for_job`, then generate with `generate_shots` (batch) or `generate_image` using each `enhancedPrompt` verbatim and the same references. Never send enhanced prompts to `generate_storyboard`; it rewrites them into storyboard panels.
- For "quote", call `quote_generation`; do not start a generation job. It is a free dry run of the full validation — quote the exact params (integer `duration`, real arrays) and check `pricedInputs` before quoting the total.
- For "list productions" or "list assets", use the matching MCP read tool.
- If the MCP call fails for auth, report that Elegiac needs MCP authentication. Do not open a browser or attempt OAuth manually unless the user asks.

## CLI

Only when the user explicitly asks to test or use the CLI: use the commands in `references/elegiac-cli.md` (auth setup, reads, quotes, generation).

## Final Response

Report per the conventions Reporting rules, plus the model used when available. For images, render the result inline with Markdown when the host supports it:

```markdown
![Generated image](RESULT_URL)
```

For videos and audio, return a labeled watch/listen link. Use Markdown image syntax for `.mp4` or `.mp3` URLs only when the host explicitly supports inline media rendering.

## Related skills

- Multi-frame story work → `elegiac-storyboard` / `elegiac-shotlist`
- Finding or locking a look first → `elegiac-style-explorer` / `elegiac-brand-memory`
- Multi-asset packs → `elegiac-campaign-pack`

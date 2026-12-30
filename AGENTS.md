# 醒来 AWAKEN — production notes

## Episode files (per EPxx folder)
- `script_monologue.md` — script; style rules in `prompt.md`
- `image_prompts.md` — Nano Banana (Gemini 3 image) stills + Veo animation prompts; attach `EP08/EP08_1.png` as character reference
- `elevenlabs_part1.txt`, `elevenlabs_part2.txt` — voice text, generated from script

## ElevenLabs
- Model: Eleven v3, stability Natural, speed 0.75–0.8
- v3/v4 ignore `<break time=...>` tags. Use `……` on its own line for each [停顿], blank lines between sentences
- Delivery tags sparingly, e.g. `[softly, slow, warm late-night voice]` at start of each part, `[whispers]`, `[sighs]`, `[gently]`, `[warmly]`
- Split script into 2 parts at a section boundary; strip headings and [IMAGE] lines

## Content rule
- Host's real-life trigger for withdrawal must never be mentioned or hinted (no marriage, relatives, CNY questions, peer comparison)

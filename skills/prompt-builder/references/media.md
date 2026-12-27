# Image, video, voice, and music tools

Checked on 26 December 2026. These tools change often, so confirm the current version and parameters before including any.

## Images

Describe what should be visible. Cover the use, subject, action, setting, composition, lighting, medium, and palette, and skip whatever does not matter to the user. Concrete details beat mood words: "low sun from the left, long shadows" rather than "beautiful lighting".

```text
[Medium and use] of [subject] [action], in [setting].
Composition: [framing, viewpoint, where the subject sits, empty space for text]
Light and color: [source, direction, palette]
Text in the image: "[exact words]", [position, lettering]. No other text.
Avoid: [only faults that are likely here]
```

- **ChatGPT and GPT Image**: plain descriptive language works. Quote exact text and give its position. Number each reference image and say what it is for. Size, quality, and transparency are settings in the API. Source: https://developers.openai.com/api/docs/guides/image-prompting
- **Midjourney**: short descriptive phrasing, with parameters at the very end, such as `--ar 16:9`. Leave out the version flag unless the user needs a particular version. Source: https://docs.midjourney.com
- **Stable Diffusion, Flux, ComfyUI**: ask which checkpoint is loaded, because prompt style, weighting, and negative prompts differ between them. Give positive and negative prompts in separate blocks only when the model uses both.

### Editing an existing image

Describe the change, not the whole picture. Tell the user to attach the image.

```text
Change only [specific element]: [what it should become].
Keep the same: [identity, pose, framing, lighting, background, text].
```

Make one change at a time and repeat what must be kept, since details drift over several edits. If an area must stay pixel-identical, composite the edit into the original.

## Video

Write one shot per prompt unless the tool supports several. Cover the subject, one main action that fits the clip length, the setting, camera framing and movement, light, and style. Describe sound in separate sentences, with spoken lines in quotes and the speaker named. When starting from an image, describe the motion rather than what the image already shows. For several shots, repeat the same character and setting description word for word.
Veo source: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide

## Voice

Separate the script from the direction. Give the speaker, emotion, pace, and pauses, and spell out numbers, abbreviations, and difficult names as they should be said. Use only the markup that the chosen voice model documents.

## Music

Give the genre, tempo, instruments, vocal type, mood, and how the track develops. Keep lyrics apart from the style description, with labeled sections. Describe musical qualities rather than asking for a copy of a living artist.

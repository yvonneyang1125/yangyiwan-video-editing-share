---
name: yangyiwan-video-editing-share
description: Portable workflow for speech-led AI video editing, including Remotion or ChatCut project setup, conservative rough cuts, visual planning, demo evidence alignment, captions, sound effects, rendering, quality checks, and episode retrospectives. Use when a creator asks to edit, revise, render, caption, add sound, align demos, or review a short-form talking-head AI video.
---

# 杨一万视频剪辑分享版

Use this skill as a portable editing workflow. Keep the actual standards in the project's own canonical template; do not duplicate a second private knowledge vault.

## Required project setup

Before editing, identify the project's knowledge-vault root and locate:

`<knowledge-vault-root>/20-AI内容/04-视频生产/剪辑协作启动模板.md`

Read that template completely before making substantive edits. If the project does not have this file, copy `references/editing-workflow-template.md` into its own knowledge vault as `剪辑协作启动模板.md` and use that copy as the canonical template.

Never create a staging vault, mirror vault, or hidden knowledge-library copy. Temporary renders may live in an engineering output directory; project notes, episode retrospectives, and official asset descriptions belong in the active vault.

## Start every episode

1. Locate the episode folder and read its script, final voiceover, existing retrospective, asset notes, and version history.
2. Lock one voiceover master, one final script, protected sentences, demo ranges, original-audio requirements, canvas, frame rate, sample rate, and delivery format.
3. Confirm the tool: Remotion, ChatCut, FFmpeg, or a deliberate division of labor. Never infer the tool from browser state or an old task.
4. Audit media parameters and inspect the actual frames. Do not choose demo ranges from filenames or approximate topics.
5. Build the map `spoken sentence -> visual -> demo timecode -> animation -> sound cue` before batch editing.

## Editing rules

- Start with a conservative rough cut. Remove clear repeated takes, obvious false starts, unusable footage, and genuinely excessive pauses; retain natural breaths, connectors, and meaningful pauses.
- Keep cuts away from half-sentences, keywords, and sentence-ending breaths. Save experimental fine cuts as new versions.
- Use people for judgment, emotion, transitions, and review; demos for operation and evidence; diagrams for abstract relationships; the final showcase for result payoff.
- Do not keep a fixed presenter corner or demo inset throughout the entire video. Let the role of the content determine scale, shape, and position.
- Every page needs a clear conclusion. Add real evidence or a relationship diagram for complex claims; do not fill empty space with meaningless English, stickers, or decorative containers.
- Demo footage must match the spoken operation or evidence exactly. Verify every in/out point by viewing frames.
- If the voiceover enumerates items, reveal them in the same order. If it does not enumerate items, reveal the group once rather than faking item-by-item narration.
- Add sound effects for meaningful actions or structural changes. Do not add a transition sound to every page or an item sound where the voiceover does not enumerate items.
- Captions must match the final spoken audio word for word. Keep one centered line, use static keyword enlargement/color, and avoid karaoke-style highlighting.
- Render representative keyframes and continuous samples before the full render. Do not overwrite an approved version.

## Tool routing

- **Remotion**: complex pages, diagrams, evidence cards, spatial transitions, JSON captions, multi-layer compositions, and frame-accurate animation.
- **ChatCut**: editable rough cuts, ordinary captions, BGM, volume, ducking, and basic timeline assembly when the project is a ChatCut project or the user explicitly chooses it.
- **FFmpeg**: exact trimming, media normalization, long raw-video concatenation, loudness analysis, black-frame checks, and complete decode checks.

## Rendering and QA

Before delivery, verify:

- no half-sentence cuts, broken breaths, or unsynchronized ripple edits;
- page content, demo content, animation, captions, and sound cues follow the spoken meaning;
- captions are verbatim and highlighted words exist in their caption text;
- no black frames, unexpected silence, clipping, or demo-source mismatch;
- frame count, frame rate, resolution, pixel format, audio sample rate, channel count, container duration, LUFS, true peak, AAC tail, and complete decode;
- source and archived delivery files have matching hashes;
- the final episode retrospective records the version, duration, delivery path, changes, issues, and verification result.

## Knowledge maintenance

Write episode-specific facts only in that episode's retrospective. Update the canonical editing template only when a rule has been validated across episodes. Link the retrospective to the template instead of copying the whole SOP. Keep all updates in the active knowledge vault.

## Portable path convention

Replace `<knowledge-vault-root>` with the recipient's own vault path. Do not hard-code another person's home directory, episode path, project path, or temporary directory into this Skill.

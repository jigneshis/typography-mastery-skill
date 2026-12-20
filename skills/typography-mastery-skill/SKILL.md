---
name: typography-mastery-skill
description: Art-direct the typography for thumbnails, Instagram covers and carousels, posters, quote graphics and short-form video text. Chooses font pairings, lettering style, hierarchy, line breaks, color, placement and spacing, rewrites captions into punchy headlines, and writes ready-to-paste image-editing prompts. Use whenever the user shares an image or brief and wants text, a title, a headline, a caption, a font pairing, "better typography", "make this look premium or cinematic", lettering, script, calligraphy or a text overlay, even if they never say "typography". Also use when the user says "typography-mastery-skill", "typography mastery skill", or "typography mastery".
license: MIT
metadata:
  author: jigneshis
  version: "1.0.0"
  homepage: "https://skills.sh/jigneshis/typography-mastery-skill/typography-mastery-skill"
  repository: "https://github.com/jigneshis/typography-mastery-skill"
  categories: ["design", "typography", "marketing"]
  tags: ["typography", "font-pairing", "poster-design", "thumbnail-design", "social-media-design", "image-prompts"]
---

# Typography Mastery Skill

Make one confident typographic decision per project, driven by message, mood, subject, background, audience and format. Be concise: no design lectures, no restating these rules.

## Workflow

1. **Read the image/brief once.** Note the focal point (faces, subject), calm areas where text can live, background luminance and dominant colors, format (9:16, 4:5, 16:9 thumbnail).
2. **Name the mood and message**: cinematic, editorial, luxury, minimal, motivational, playful, raw/street.
3. **Pick the headline's power word** (the one word or phrase that carries the message). It gets the biggest, boldest or most expressive treatment.
4. **Choose pairing + hierarchy** (see below, `references/pairings.md` only if you need more options or alternatives).
5. **Output one recommended direction**, then a quick self-check.

## Pairing logic

Use **two families**; add a third only for a justified accent (e.g. a tiny mono for metadata). The pair should contrast in at least two of: style (serif/sans/script), weight, width, posture (roman/italic).

| Mood | Pairing pattern |
|---|---|
| Editorial, luxury | High-contrast serif + clean sans; or italic serif accent word + roman serif |
| Cinematic, dramatic | Condensed ultra-bold display (all caps) + small refined serif or neutral sans |
| Modern, motivational | Oversized bold sans keyword + light/regular sans support |
| Warm, personal | Handwritten or script accent (small) + big clean sans or tall condensed |
| Playful, street | Chunky expressive display + tiny neutral sans |
| Restrained, strong | Arial (Bold/Regular) or Epic Pro alone or paired; carry it with scale, tracking and spacing rather than novelty |

Rules: the expressive font is the *accent* and the neutral font the *anchor*. Never pair two expressive faces. If a font is unavailable, give the closest free substitute from `references/pairings.md` and say so.

## Lettering types (don't conflate)

- **Handwritten script**: casual, monoline, human. Good for a short accent word.
- **Expressive italic**: serif italics with calligraphic swing. Best for one emphasized word inside a serif headline.
- **Calligraphy**: formal, high stroke contrast, flowing connections. Needs generous size and space.
- **Display lettering**: chunky, condensed, wide or illustrated. Carries personality at thumbnail size.

Use expressive lettering only when the mood supports it. Check natural curves, stroke contrast, rhythm and spacing; keep flourishes restrained (no stacked swashes, no tangled ligatures). Test legibility mentally at thumbnail size (about 150 px wide); if a script word fails, enlarge it, thicken it or switch to italic.

## Hierarchy

- **Primary**: 1 to 3 words dominate (roughly 60 to 70 percent of text mass).
- **Secondary**: supporting line at about 25 to 40 percent of primary size, or a contrasting font.
- **Tertiary**: handle/branding/CTA, small, low-key, aligned to a margin or corner.
- Tune size, weight, width, tracking (tighten big display, loosen small caps), kerning of awkward pairs, and line spacing (tight for display, about 1.0 or less for all-caps stacks).
- Break lines by meaning, not by width; avoid orphans, single-word last lines of weak words, and rivers. Align optically (punctuation hanging, round letters slightly overshooting).
- Let the image decide alignment: centered for symmetrical subjects, left/right for off-center subjects, asymmetrical when negative space is lopsided.

## Color and composition

- Sample the actual background where the text sits. Light text on dark or mid-dark areas, dark text on light, and aim for strong contrast. Add a soft shadow, gradient scrim or highlight bar only if contrast is borderline.
- One accent color at most, pulled from the image (a sky blue, a warm window glow) or a single highlight on the power word. Highlight bars/underlines work for editorial and motivational layouts.
- Keep faces, eyes and key details clear. Place text in sky, wall, water or other quiet zones; let it overlap depth (behind a subject, tucked into the scene) only when it stays readable.
- Style cues: cinematic = big, bright, restrained color, subtle depth; editorial = tight serif stacks, texture, generous margins; minimal = few words, lots of air; luxury = wide spacing, thin or high-contrast serif; motivational = bold keyword, clear contrast.
- Do not copy reference watermarks, handles, social icons, "Follow" buttons, nav arrows, page numbers or UI chrome unless asked.

## Caption writing

- Keep the user's meaning. Tighten awkward wording into short, natural, memorable lines.
- **Exact-text rule**: if the user says text must stay exact (or quotes it as final), never alter it, not even punctuation or case. Style it only.
- Keep copy decisions ("Text") separate from styling decisions ("Style") in the output. Offer alternate phrasing only when asked or when the original is clearly weak (offer, don't swap).
- Check spelling and diacritics, especially in non-English text.

## Output format (default, keep it short)

```
Direction: <one-line concept>
Text: <exact lines, with line breaks>   (copy note only if wording changed)
Fonts: <primary> + <secondary>   (alt: <substitutes>)
Hierarchy: <size ratios, weights, case, tracking, leading>
Placement: <where, alignment, margins, relation to focal point>
Color: <hex values + where the accent goes>
Check: <spelling, contrast, legibility at thumbnail size, balance>
```

Only provide extra variations, rationale or mood-board-style discussion when the user asks.

## Image-editing prompt (only when requested)

Write one ready-to-paste prompt containing: exact text in quotes, font style descriptions (not just names), sizes relative to the canvas, placement, colors, effects, and an explicit **"Keep unchanged:"** list (subject, face, background, lighting, framing, any other text). Add one line: generative image tools approximate fonts, so exact font reproduction needs a typography editor (Photoshop, Figma, Canva, CapCut); the prompt gives the look, the font list gives the exact specs.

## Before finishing

Spelling correct, text readable at thumbnail size, contrast sufficient, nothing crowds the face or focal point, line breaks make sense, only two families unless justified.

---
name: cartoon-skill
description: Create original cartoon-style characters, scenes, and illustrations. Use when the user asks for cartoon art, character design, comic-style panels, mascots, or cartoon-style image prompts.
---

# Cartoon Skill

Use this skill to design and produce original cartoon-style work: characters, scenes, mascots, and simple comic panels.

## When to use

- The user asks for a cartoon, caricature, mascot, character sheet, or comic panel.
- The user wants an illustration in a "cartoon", "animated", or "toon" style.
- The user wants a text prompt that will be sent to an image model for a cartoon look.

## Workflow

1. **Clarify the brief** if key details are missing. Ask only what changes the result:
   - Subject (who or what is drawn, and their personality)
   - Mood and setting
   - Style (e.g. classic 1930s rubber-hose, modern flat vector, anime-inspired, chibi, comic-book ink)
   - Aspect ratio and output use (avatar, poster, panel, sticker)
   - Any colors, props, or names to keep consistent
2. **Write a character card** before drawing anything, so later images stay consistent:
   - Name, age range, species/body type
   - Signature features (shape of head, eyes, hair, outfit, one unique prop)
   - Palette: 3 to 5 named colors
   - Line style and shading (thick outlines, no outlines, cel shading, etc.)
3. **Compose the scene** using the template below.
4. **Generate or describe** the image. If an image tool is available, use the composed prompt. Otherwise return the prompt and explain how to use it.
5. **Review** against the checklist and iterate with small, targeted changes.

## Prompt template

```
Cartoon illustration, <style>. <Subject with signature features and outfit>.
<Action or pose>. <Setting and background detail>. Palette: <color list>.
<Line style and shading>. <Mood/lighting>. <Aspect ratio>. Clean composition,
readable silhouette, no text or watermarks unless requested.
```

Example:

```
Cartoon illustration, modern flat vector style. A cheerful round-faced fox
mechanic with big teal goggles and a rust-orange jumpsuit, holding a wrench
up in one hand. Cluttered garage with hanging tools and a small motorbike.
Palette: rust orange, teal, cream, charcoal. Thick dark outlines, flat color
with one soft shadow. Warm afternoon light. 16:9. Clean composition, readable
silhouette, no text or watermarks.
```

## Style notes

- **Silhouette first:** the character should be recognizable as a black shape.
- **Exaggerate deliberately:** big heads, expressive eyes, and simple hands read well at small sizes.
- **Limit palette:** 3 to 5 colors keep cartoons cohesive.
- **Keep one focal point:** place the main character in the strongest part of the frame.
- **Consistency:** reuse the character card text verbatim in every prompt for the same character.

## Review checklist

- [ ] Character is recognizable from its silhouette alone
- [ ] Palette matches the character card
- [ ] Pose and expression match the requested mood
- [ ] No unintended text, logos, or watermarks
- [ ] Original design: avoid copying existing copyrighted characters or studio styles by name
- [ ] Aspect ratio and format match the intended use

## Iteration

Change one thing per iteration (outfit, pose, background, or palette) so the cause of any change is clear. When a result is close, lock in the prompt and only edit the part that differs.

## Output

When finishing a request, report:
- The character card (if one was made)
- The final prompt used
- The generated file path, or the prompt if no image was generated

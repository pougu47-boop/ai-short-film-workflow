# AI Short-Film Workflow

A personal workflow for making cinematic AI short videos end to end:
prompt design, generation, frame-level review, and agent-driven editing.

By [@pougu47-boop](https://github.com/pougu47-boop) · X [@Gu333P36569](https://x.com/Gu333P36569)

## What this is

I build short cinematic clips with AI video models and a personal AI agent.
The work is mostly about control: getting a generated face to look like a real
person instead of a polished AI render, keeping character and outfit
consistent across shots, and turning isolated 5-second clips into an edited
piece instead of a pile of files.

## Sample frames

| Wuxia bridge, Jiangnan drizzle | Rainy-night café close-up |
| --- | --- |
| ![Wuxia bridge](frames/wuxia-bridge.jpg) | ![Café](frames/cafe.jpg) |

| University library, late afternoon | Winter-dawn train platform |
| --- | --- |
| ![Library](frames/library.jpg) | ![Platform](frames/platform.jpg) |

## Videos

All clips are in [`videos/`](videos/):

1. [Wuxia bridge, photorealistic](videos/01-wuxia-bridge-photoreal.mp4) — Jiangnan drizzle, oil-paper umbrella, crane-down shot.
2. [Wuxia bridge, 2D anime](videos/02-wuxia-bridge-anime.mp4) — same scene, hand-drawn style, peach-blossom dusk.
3. [Wuxia bridge, live-action period film](videos/03-wuxia-bridge-live-action.mp4) — golden hour, 35mm anamorphic look.
4. [Rainy-night café close-up](videos/04-cafe-closeup.mp4) — tired gaze to recognition to a genuine smile.
5. [Winter-dawn platform close-up](videos/05-platform-closeup.mp4) — breath plume, a snowflake, quiet relief.
6. [University library close-up](videos/06-library-closeup.mp4) — the reference for the de-AI-look standard below.
7. [Riverside sunset close-up](videos/07-riverside-closeup.mp4) — first version, rejected as too polished and too mature.
8. [Riverside sunset, revised](videos/08-riverside-closeup-revised.mp4) — regenerated after that feedback.

## The prompt standard

Every clip is specified like a shot list, not a wish:

- **Camera**: lens, aperture, movement (dolly-in, arc, rack focus), framing.
- **Light**: film stock reference (Kodak Vision3 250D/500T), practical sources,
  time of day, no creamy glamour lighting.
- **Physics**: wind direction, petal/rain behaviour, hair and fabric response.
- **Performance**: a three-stage micro-expression arc — restrained baseline,
  an external trigger, eyes smiling before the mouth.
- **Negative constraints**: explicit bans on the usual AI tells.

### De-AI-look rules for young characters

The single biggest lesson so far: words like "radiant", "captivating",
"luminous makeup" and "glossy waves" push a 20-year-old college student into a
mature, lead-actress render. The fix that works:

- Bare matte skin, visible pores, peach fuzz, faint under-eye shadow.
- Subtly asymmetrical, unretouched face.
- Plain matte claw clip or low ponytail, wispy flyaways.
- Faded everyday clothes instead of styled outfits and jewellery.
- Restrained expressions; no sparkling, enchanting smiles.

## Agent tooling around the clips

The clips are only half of it. Around them I run a personal agent (Muse) with
custom skills I installed and adapted:

- **Video prompt workflow** — six-part prompt template, multi-segment
  stitching with snapshot continuity, frame extraction for review.
- **Concat MCP editing** — the open-source Concat video editor driven through
  its MCP server from a cloud VM: create project, import clips, sequence the
  timeline, add titles/captions, export. Export needed a software Vulkan
  renderer (Mesa lavapipe) on the GPU-less VM; verified 1280×720 H.264 output.
- **X search via Grok** — a skill that searches current discussion on X through
  the Grok Build CLI, used for tracking what people are saying about AI video
  tools.
- **Last-30-days research, web scraping (Scrapling), animated-short-film
  pipeline, video pre-production planning** — installed as agent skills for
  research and planning around each project.

## What I want to build with Grok

- Use Grok's X search and API inside the agent workflow for real-time
  research on AI video tools, models and audience reactions.
- Use Grok Build as a second coding agent for the editing/automation glue
  (MCP servers, frame-check scripts, stitching pipelines).
- Test Grok's image/video generation against my current prompt standard,
  especially the de-AI-look rules above, and publish honest comparisons.

## Status

Active personal project, iterated daily. Clips are generated, reviewed frame
by frame, and re-prompted when a character reads as too polished or too old
for the role.


## Maintenance

Actively maintained by the author. New clips, prompt revisions and workflow
notes are added as they are produced; issues and suggestions are welcome.

## License

MIT — see [LICENSE](LICENSE). The workflow notes and prompt templates may be
reused freely; please credit the author for the video clips.

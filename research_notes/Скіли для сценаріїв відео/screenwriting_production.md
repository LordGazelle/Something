# Screenwriting, Ad Scripts and Video-Direction Agent Skills (state as of 29 Nov 2026)

Method note: all numbers come from github.com pages or raw.githubusercontent.com files fetched on 2026-11-29. In this session skills.sh, smithery.ai, claudskills.com and vibehackers.io did not resolve because the network allowlist blocked them, so marketplace install counts and the smithery skill texts could NOT be verified. Several repos given in the brief have been renamed and now redirect.

## Q1. Verified candidate list: repo, stars, last commit, license

### Takeaway
Of the starting candidates, only SallyRS/video-director (33 stars, active Nov 2026, MIT) and Utopai-Research/pai-code `script-compose` (362 stars, last commit Sep 2026, restrictive custom license) could be verified end to end. The rfxlamia "screenwriter" skill exists, but its SKILL.md could not be found on GitHub at a guessable path, and the LeoYeAI "screenwriting-video" skill is not in that repo's current index.

### Cited Findings
**SallyRS/video-director**
- 33 stars, 3 forks, MIT, 21 commits. Description: "Claude Code skill that directs short videos from brief to render: design options, storyboard, motion spec, HyperFrames build and render checks." — [GitHub](https://github.com/SallyRS/video-director)
- First public release on 6 Nov 2026. Latest commit on 11 Nov 2026: "Planning rules for generated clips, adapted from DirectorSKILL (1.9.0) (#16)". The repo is very new (under one month old). — [Commits](https://github.com/SallyRS/video-director/commits/main)

**Utopai-Research/pai-code** (the brief's "utopai-research/pai-pro" now redirects here)
- 362 stars, 45 forks, 170 commits. Description: "Local AI filmmaking studio — skills, canvas, timeline — driven from your coding agent." — [GitHub](https://github.com/Utopai-Research/pai-code)
- License: "PAI PRO Sustainable Use License". It permits personal use, non-commercial research and internal business use. Commercial use of the Skills requires an explicit agreement. — [GitHub](https://github.com/Utopai-Research/pai-code)
- `skills/` contains groups-compose, image-compose, script-compose, story-to-video-workflow, video-compose and voice-compose. — [skills dir](https://github.com/Utopai-Research/pai-code/tree/main/skills)
- Latest commit: 29 Sep 2026. Earlier commits are dated 25 Sep, 11 Sep and Aug–Jul 2026. — [Commits](https://github.com/Utopai-Research/pai-code/commits/main)

**rfxlamia/skillkit** (formerly claude-skillkit; old links redirect)
- 105 stars, 15 forks, Apache-2.0, 201 commits. The root `skills/` dir holds only `skillkit` and `skillkit-help`. — [GitHub](https://github.com/rfxlamia/skillkit)
- Latest commits shown are dated 25 Mar 2026 (12 commits that day), so the repo has been inactive for about 8 months. This is a staleness flag. — [Commits](https://github.com/rfxlamia/skillkit/commits/main)
- In marketplace.json, the plugin `skillkit-creative` (source `./bundles/creative`, v1.0.0, Apache-2.0) bundles thread-pro, storyteller, screenwriter, creative-copywriting, imagine and diverse-content-gen. — [marketplace.json](https://raw.githubusercontent.com/rfxlamia/skillkit/main/.claude-plugin/marketplace.json)
- Both `bundles/creative` and `bundles/creative/skills/screenwriter/SKILL.md` returned 404, so the actual file location is unverified. — [tree attempt](https://github.com/rfxlamia/skillkit/tree/main/bundles/creative)
- Search-engine snippets of skills.sh and aggregators describe the skill as follows: it "transforms creative concepts into professional screenplay documents optimized for AI-powered video production pipelines", writes XML-tagged markdown, paces for 5–10 minute short films (8–15 scenes), contains only markdown with no executable code (agent-trust-hub audit), and shows about 102 stars (another listing says 91). I could not open these pages myself. — [skills.sh listing](https://skills.sh/rfxlamia/claude-skillkit/screenwriter); [audit](https://skills.sh/rfxlamia/claude-skillkit/screenwriter/security/agent-trust-hub)
- A sibling repo, rfxlamia/flow, has the same screenwriter skill: 2 stars, 2 commits, no description, folders `.bmad`, `.claude`, `creative-studio`, `docs`. — [GitHub](https://github.com/rfxlamia/flow)

**LeoYeAI/openclaw-master-skills** (now redirects to LeoYeAI/agent-master-skills)
- The site shows "2.2k" stars, 339 forks, MIT and 109 commits. It calls itself a curated collection of "2700+" skills, "Refreshed daily by MyClaw.ai". — [GitHub](https://github.com/LeoYeAI/openclaw-master-skills)
- The current index lists NO screenwriting-video skill. Its video entries are ltx-video, video-frames, sglang-diffusion-video and citedy-video-shorts. Skill counts are inconsistent (2700+, 3233+ and 388). Some listings are malformed. — [GitHub](https://github.com/LeoYeAI/openclaw-master-skills)
- A "screenwriting video" skill page exists on vibehackers.io, but that host was unreachable, so I could not verify its author or source. — [vibehackers.io](https://vibehackers.io/claude-code/skills/screenwriting-video)

**AlterLab-IEU/AlterLab-FC-Skills** (newly found)
- 23 stars, 2 forks, MIT, 42 commits, release v1.2.0. It has 72 skills "for communication students" across 6 departments. The CDM department includes Screenwriter, Pre-Production (shot lists), and Animation Pre-Viz (storyboards/animatics). PR & Advertising includes Copywriter (scripts, AIDA) and Creative Brief. GenAI includes Camera Director and Talking Head. — [GitHub](https://github.com/AlterLab-IEU/AlterLab-FC-Skills)
- Latest commit: 30 Mar 2026, so it has been inactive for about 8 months (stale). — [Commits](https://github.com/AlterLab-IEU/AlterLab-FC-Skills/commits/main)

**modelstudioai/skills** (Alibaba ModelStudio/Bailian; newly found)
- 60 stars, 9 forks, Apache-2.0, 473 commits. It contains `spark-video` (end-to-end short-film production: screenwriting, direction, render, stitch; the entry skill registers as `spark-video-episode`) and `vox-video-director` (beat maps, collage keyframes). It also curates the 3rd-party skills `shanyin-screenwriting-master` (live-action screenwriting) and spark-video (JohnKeating1997). — [GitHub](https://github.com/modelstudioai/skills)
- skills.sh lists a `spark-video-screenwriter` under modelstudioai/skills, which the search snippet describes as a long-form AI-video screenwriter role. I did not verify this. — [skills.sh](https://www.skills.sh/modelstudioai/skills/spark-video-screenwriter)

**Other names that surfaced in search only (unverified):** smithery.ai `scriptwriting` and `script-writer`, nguyendinhquocx/code-ai `script-writer`, jmsktm/claude-settings `script-writer`, firatcand/founder-skills `script-writer-skill`, bybren-llc/story-systems-template `writers-room` / `rewriting-methodology`, and a "Scriptwriter Skill" on mcpmarket. — [search results: skills.sh smithery scriptwriting](https://skills.sh/site/smithery.ai/scriptwriting); [script-writer](https://www.skills.sh/site/smithery.ai/script-writer); [writers-room](https://skills.sh/bybren-llc/story-systems-template/writers-room); [mcpmarket](https://mcpmarket.com/tools/skills/scriptwriter-skill)

### Inferences
- By verified stars, the ranking is pai-code (362, but the stars count the whole studio, not script-compose) > skillkit (105, whole toolkit) > modelstudioai (60) > video-director (33) > AlterLab (23). Star counts reflect the parent repos, not the individual screenwriting skills.
- By activity, video-director (Nov 2026) and pai-code (Sep 2026) are live. skillkit and AlterLab (Mar 2026) are stale.

### Gaps
- Install counts on skills.sh, smithery and skillsmp could not be checked because those hosts were blocked.
- The rfxlamia screenwriter SKILL.md text and the smithery scriptwriting/script-writer texts could not be read.
- No license file was visible for rfxlamia/flow.

## Q2. Methodology from the actual SKILL.md files

### Takeaway
video-director is the only skill that covers the full chain for short ads/socials: brief, script table, storyboard, motion spec, timing per beat, render. script-compose is a lean screenplay-to-shots splitter with concrete speech-pace math. AlterLab screenwriter is a classic feature/short-film screenwriting tutor.

### Cited Findings
**video-director SKILL.md** — [raw](https://raw.githubusercontent.com/SallyRS/video-director/main/skills/video-director/SKILL.md)
- Scope: films of about 6 s to 3 min that mix motion graphics with generated or supplied photos and footage. It excludes screen recordings, captioning existing footage, and single stings.
- There are 8 types with their own reference files, including "social short" and "live-action story ad". It runs as a gated 12-phase flow: brief (`brief.md`, "never invented"), style, script/story, references, 2–3 direction options as real frames, look decisions, storyboard, motion spec, sound, animated test of the 2–4 hardest scenes, full build plus cutdowns, and polish rounds.
- Script format: `script.md` is a table with scene, lines, narration, and a proof column for launch/demo films. "The script stays the user's", meaning its wording and order are kept. It avoids "Introducing" openers.
- Story rules: hook in the first 1–3 s with the strongest picture or a felt situation, not a logo. One promise by the second beat, with everything after as evidence. "One job per beat", and the key moment gets about 2x the time. "One turn or change of energy past the middle." Opening and closing devices are deliberate. The film must work with sound off unless it is narration-led.
- Timing per type: social short beats are about 1–3 s (up to 4 s if calm). Explainers use one narrated sentence per scene (3–6 s). Launch scenes run 4–6 s. Brand film units are 1–3 s.
- Storyboard: JSON storyboard rendered to a zoomable HTML review page with start and end frames per scene, side-by-side transitions, and pinned notes ("Copy all notes"). Motion spec: every change gets a named move, timing and easing. "If nothing survives, it is a slide change." "No bounce or elastic easing on text."
- People: show the face of anyone named on screen and cast deliberately. Generated clips must not contain text, UI or logos. Live-action ads get the test stage from the start.
- Dependencies: Python 3 scripts, HyperFrames, ffmpeg, optional Higgsfield (clips), Codex (images), Clipwing (sfx), Suno (paid, music), and optional Gemini API.
- Weaknesses noted in the file: phase numbering is inconsistent. Detailed dialogue-writing rules live in `references/sound-and-voice.md`, which I did not read.

**pai-code script-compose SKILL.md** — [raw](https://raw.githubusercontent.com/Utopai-Research/pai-code/main/skills/script-compose/SKILL.md)
- Triage: an existing screenplay is used verbatim. A story or concept gets a one-paragraph sketch, then a rewrite on approval.
- Rewrite rules: `INT./EXT. LOCATION - TIME` slugs, present-tense action, caps cues, no scene numbers, and "no camera directions (belong to video-compose)". User-quoted dialogue is kept verbatim. Dialogue should reveal motive, conflict or relationship.
- Speech pace: about 2.2–2.5 words/s plus room for reaction. Default length is 30–45 s ("do not overshoot"). It asks rather than pads. It flags scope above about 3 min.
- Shot split: at most 15 s per shot, about ceil(total/15) shots, verbatim slices. Silent action is about 3–5 s. It extracts characters, variants, locations, voices and missing anchors.
- It is tightly coupled to the PAI server (`canvas_mutate.js`, `workflow.json`, `PAI_REPO_ROOT`). It does not generate anything itself and hands off to image-, video- and voice-compose.

**AlterLab cdm-screenwriter SKILL.md** — [raw](https://raw.githubusercontent.com/AlterLab-IEU/AlterLab-FC-Skills/main/skills/cdm/alterlab-cdm-screenwriter/SKILL.md)
- It uses three-act structure, Save the Cat (14 beats), the Syd Field paradigm and 8-sequence pacing, with short-film compression for 5–20 min. Workflow: premise, beat sheet, scene-by-scene draft, dialogue polish.
- Rules: "Every screenplay page equals approximately one minute of screen time". Dialogue is never on the nose and relies on subtext. Each voice must pass the "cover the name" test. Parentheticals are used sparingly. No camera direction in spec scripts.
- Output is markdown (`{project}-screenplay.md`) in industry format. There is no Fountain mention and no commercial template.

### Inferences
- For a 55-second emotional social video with on-camera speakers, the best fit is video-director. It handles social-short beat timing, hook, a single turn past the middle, a storyboard review loop and people casting rules. Its downsides are heavy tooling (HyperFrames, paid tools) and its youth (about 3 weeks of history, 33 stars).
- script-compose's 2.2–2.5 words/s rule gives about 120–135 spoken words for 55 s, and its ≤15 s shot rule gives about 4 shots. Both are useful heuristics, but the skill is unusable outside PAI without rewriting, and the license blocks commercial use.
- AlterLab and rfxlamia screenwriter (by description) target 5–20 min and 5–10 min films. Their structure scales poorly to 55 s, and both are stale.
- No verified skill uses the Fountain format. None has a dedicated ad/commercial methodology with a shot table that includes timecodes, apart from video-director's per-scene timing and motion spec.

### Gaps
- I could not read video-director's `references/types/social-short` and `live-action story ad` files or `sound-and-voice.md`.
- I could not read spark-video, shanyin-screenwriting-master or vox-video-director SKILL.md files (time budget).

## Q3. Curated awesome lists and official Anthropic skills

### Takeaway
Neither the official anthropics/skills repo nor the two big awesome lists contain a screenwriting, storyboard or video-script skill. Discovery of these skills happens through registries (skills.sh, smithery, claudemarketplaces) and vendor collections (modelstudioai, AlterLab, LeoYeAI).

### Cited Findings
- anthropics/skills `skills/` has 19 folders (academy-guide, algorithmic-art, brand-guidelines, canvas-design, claude-api, discernment-nudge, doc-coauthoring, docx, frontend-design, internal-comms, mcp-builder, pdf, pptx, skill-creator, slack-gif-creator, theme-factory, web-artifacts-builder, webapp-testing, xlsx). None is for video or scripts. — [GitHub](https://github.com/anthropics/skills/tree/main/skills)
- ComposioHQ/awesome-claude-skills (80.5k stars) has no script, screenplay or storyboard entries. Its video-adjacent entries are Video Downloader, youtube-transcript, Pixelbin-Media-Generation, YouTube/TikTok/Instagram Automation, Competitive Ads Extractor, and Content Research Writer (hooks). — [GitHub](https://github.com/ComposioHQ/awesome-claude-skills)
- travisvn/awesome-claude-skills (16.0k stars) has no video, script or ad entries. The closest is slack-gif-creator. — [GitHub](https://github.com/travisvn/awesome-claude-skills)
- rfxlamia's skillkit-creative bundle is listed on claudemarketplaces.com (search snippet only). — [claudemarketplaces](https://claudemarketplaces.com/plugins/rfxlamia-skillkit)

### Inferences
- Being absent from the major curated lists means none of these skills has broad community vetting. Treat star counts and registry badges as the main signals, and read each SKILL.md before installing.

### Gaps
- skillsmp.com and the claudemarketplaces listings were not opened. Other awesome lists (e.g. VoltAgent, hesreallyhim) were not checked within the time budget.

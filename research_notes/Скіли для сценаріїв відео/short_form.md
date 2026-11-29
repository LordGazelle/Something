# Short-form vertical video script skills (Reels / TikTok / Shorts, 15–90 s): verified candidate list

Research date: 2026-11-29. How the data was gathered:
- Star, fork and commit counts and last-commit dates come from github.com repo pages and commits pages, read with WebFetch.
- SKILL.md text comes from raw.githubusercontent.com, downloaded with curl and read in full or in large part.
- Third-party directories were unreachable. skills.sh, skillsmp.com, clawhub.ai and robcressy.com did not resolve from this session (DNS blocked by the network allowlist). No install count from any directory is verified, and every install count is marked "not verified".
- The GitHub MCP/API was also not available for these repos.

## Q1. Repo facts: URL, stars, last commit, license

### Takeaway
Six GitHub candidates were verified, and all had commits in 2026. Three are actively maintained as of November 2026: vargHQ/skills (Nov 18), pm-claude-skills (Nov 26), and iart-ai and minhnv (Nov 11 and Nov 5). Two are one-day dumps: vyralcontent has 1 commit (Jun 22, 2026) and rediumvex has 4 commits (May 5, 2026). Three of the user's starting candidates could not be verified: robcressy, clawhub ah-video-script-writer and mkurman/zorai-skills.

### Cited Findings

**1. vargHQ/skills, skill `video-script`** (https://github.com/vargHQ/skills/tree/main/video-script)
- 56 stars, 8 forks, MIT, 161 commits on main, "83 skills" in the repo — [GitHub repo page](https://github.com/vargHQ/skills)
- Last commit on main: Nov 18, 2026, "docs(readme): link the directory of every video skill…(#123)". The commits shown span Nov 4 to Nov 18, 2026 — [commits page](https://github.com/vargHQ/skills/commits/main)
- SKILL.md frontmatter: `license: MIT`, `version: "1.3.2"`, author vargHQ. `allowed-tools: Bash(python3:*) Read Write Edit` — [raw SKILL.md](https://raw.githubusercontent.com/vargHQ/skills/main/video-script/SKILL.md)

**2. mohitagw15856/pm-claude-skills, skill `short-form-script`** (https://github.com/mohitagw15856/pm-claude-skills/blob/main/skills/short-form-script/SKILL.md)
- Repo: 1.6k stars (the sponsor section says 1,608), 294 forks, MIT, 1,155 commits — [GitHub repo page](https://github.com/mohitagw15856/pm-claude-skills). These stars belong to a large multi-skill PM/creator repo, not to this one skill.
- Commits touching the skill folder: Nov 26, 2026 (latest), Nov 7, Oct 6, and Jun 21, 2026. The first is "v26.0.0 — the Creator stack" — [path commits page](https://github.com/mohitagw15856/pm-claude-skills/commits/main/skills/short-form-script)
- The README fetch did not list the short-form-script skill by name; it listed only `youtube-script-writer`. The file does exist at the path above (HTTP 200 from raw) — [repo page](https://github.com/mohitagw15856/pm-claude-skills)

**3. social-media-skills/skills, skill `short-form-video-script`** (https://github.com/social-media-skills/skills/blob/main/skills/short-form-video-script/SKILL.md)
- 457 stars, 88 forks, MIT, 10 commits on main, 106 skills in 14 topics. "Maintained by Frank Heijdenrijk and the team behind WoopSocial" — [GitHub repo page](https://github.com/social-media-skills/skills)
- Last commit: Oct 15, 2026. Commits span Jul 8 to Oct 15, 2026 — [commits page](https://github.com/social-media-skills/skills/commits/main)
- SKILL.md says `version: 1.0.0` — [raw SKILL.md](https://raw.githubusercontent.com/social-media-skills/skills/main/skills/short-form-video-script/SKILL.md)

**4. minhnv0807/ai-business-skills, skill `04-script-video-global`** (https://github.com/minhnv0807/ai-business-skills/blob/master/skills/en/04-script-video-global/SKILL.md)
- 719 stars, 241 forks, MIT, 133 commits. The skill count is inconsistent: the README says 147, the About section says 138 — [GitHub repo page](https://github.com/minhnv0807/ai-business-skills)
- Last commit: Nov 5, 2026 (merge of PR #31). Commits span Jul 9 to Nov 5, 2026 — [commits page](https://github.com/minhnv0807/ai-business-skills/commits/master)
- SKILL.md: version 1.0.1, license MIT — [raw SKILL.md](https://raw.githubusercontent.com/minhnv0807/ai-business-skills/master/skills/en/04-script-video-global/SKILL.md)

**5. iart-ai/tiktok-video-skills, skill `short-form-video`** (https://github.com/iart-ai/tiktok-video-skills/blob/main/skills/short-form-video/SKILL.md)
- 38 stars, 18 forks, MIT, 17 commits, 4 skills (short-form-video, caption-animation, countdown-video, lower-thirds), plus a `scripts/` folder whose contents were not inspected — [GitHub repo page](https://github.com/iart-ai/tiktok-video-skills)
- Last commit: Nov 11, 2026. Commits span Jun 22 to Nov 11, 2026 — [commits page](https://github.com/iart-ai/tiktok-video-skills/commits/main)
- SKILL.md says `version: 0.1.0` — [raw SKILL.md](https://raw.githubusercontent.com/iart-ai/tiktok-video-skills/main/skills/short-form-video/SKILL.md)

**6. vyralcontent/content-skills, skill `viral-tiktok-content`, plus viral-short-form, viral-instagram-reels, viral-youtube-shorts, viral-hooks, viral-short-form-ideas and viral-captions-and-ctas** (https://github.com/vyralcontent/content-skills)
- 311 stars, 47 forks, MIT, 1 commit, 7 skills — [GitHub repo page](https://github.com/vyralcontent/content-skills)
- Its only commit is dated Jun 22, 2026 ("viral-short-form skill") — [commits page](https://github.com/vyralcontent/content-skills/commits/main)

**7. rediumvex/viral-hooks-skill** (hooks only, not a full script; https://github.com/rediumvex/viral-hooks-skill)
- 152 stars, 17 forks, MIT, 4 commits — [GitHub repo page](https://github.com/rediumvex/viral-hooks-skill)
- All 4 commits are dated May 5, 2026, the latest being "Update README.md" — [commits page](https://github.com/rediumvex/viral-hooks-skill/commits/main)

**Starting candidates that could not be verified**
- **robcressy.com "Short Form Script Engine"**: a search snippet describes it as Rob Cressy's packaging of Kane Kallaway's (Short Form Academy) formula. Its stated output is a text hook, a spoken hook, a line-by-line script with on-screen notes, a CTA, and a "five-part self-audit". Cressy says "I did not invent this doctrine. Kane did." — [search result for robcressy.com/script-engine-skill](https://robcressy.com/script-engine-skill). The page itself would not resolve (DNS blocked). No GitHub repo was found, and the distribution method, gating, price and date are not verified.
- **clawhub "ah-video-script-writer"**: search snippets show a ClawHub listing (publisher namespace `mtsatryan`; install `openclaw skills install ah-video-script-writer`). It is described as covering "YouTube videos, documentaries, explainers, ads, courses, and cinematic content", so it is general-purpose and not short-form-specific — [clawhub.ai listing](https://clawhub.ai/skills/ah-video-script-writer), [mtsatryan listing](https://clawhub.ai/mtsatryan/ah-video-script-writer). clawhub.ai would not resolve. Downloads, version, security scan and GitHub repo are not verified.
- **mkurman/zorai-skills video-scriptwriting**: https://github.com/mkurman/zorai-skills returned HTTP 404 (the repo is missing, private or renamed). Raw paths returned 404 too. A SkillsMP listing (seen only as a search snippet) names it "video-scriptwriting" v0.1.0, MIT, under the path `nontechnical/absolutelyskilled/…`. It appears to be a re-host of the **absolutelyskilled/absolutelyskilled** skill — [skillsmp listing](https://skillsmp.com/skills/mkurman-zorai-skills-nontechnical-absolutelyskilled-video-scriptwriting-skill-md), [claudemarketplaces listing](https://claudemarketplaces.com/skills/absolutelyskilled/absolutelyskilled/video-scriptwriting). The raw path `absolutelyskilled/absolutelyskilled/main/skills/video-scriptwriting/SKILL.md` also returned 404, so its content is not verified. Its scope (storyboard, scene planning, narration) looks general rather than short-form.

**Other candidates found in search but not examined**
- openclaw/skills → sonpiaz/affiliate-skills `tiktok-script-writer`. It is affiliate-focused (hook → problem → demo → result → CTA, per the search snippet) — [GitHub](https://github.com/openclaw/skills/blob/main/skills/sonpiaz/affiliate-skills/skills/content/tiktok-script-writer/SKILL.md)
- coreyhaines31/marketingskills `social` (general social media; recommends 3 simultaneous hooks: visual, verbal and text) — [GitHub](https://github.com/coreyhaines31/marketingskills/blob/main/skills/social/SKILL.md)
- Jakeschincariol/master-skills `virality` — [GitHub](https://github.com/Jakeschincariol/master-skills/blob/main/skills/virality/SKILL.md)
- "short-video-script" on clawhub, via skills.sh, and "official-ahsbnb-short-video-script-creator" on getclawkit — [skills.sh](https://www.skills.sh/site/clawhub.ai/short-video-script), [getclawkit](https://getclawkit.com/skills/official-ahsbnb-short-video-script-creator)

### Inferences
- Not updated since mid-2026: vyralcontent (one commit, June 22) and rediumvex (May 5). Both are one-shot dumps rather than maintained projects, although both are still dated 2026.
- The stars for pm-claude-skills (1.6k) and minhnv (719) measure the whole repo, not the short-form skill. Per-skill quality has to be judged from the SKILL.md itself.

### Gaps
- Install counts from skills.sh, skillsmp.com, claudeskills.info, claudemarketplaces.com, playbooks.com, tessl.io and clawhub are all not verified, because those hosts were blocked. To get them, allow these hosts in the environment network settings.
- Last-commit date for the vargHQ `video-script` path specifically was not checked; only the repo's main branch was.
- The robcressy skill content and how it is distributed are not verified.

## Q2. Methodology encoded in each SKILL.md

### Takeaway
vargHQ `video-script` is the most rigorous. It has a 6-column timed table (time, spoken, on screen, visual, sound) and a words-per-second clock table. It defines 6 story structures with full example scripts, includes an anti-AI-cliché table and a stdlib-only Python checker, and requires a facts file so numbers are never invented. social-media-skills `short-form-video-script` is the strongest pure short-form craft framework (WATCH: muted-first, loop endings, honesty rules), but its SKILL.md is mostly a router that depends on reference files and sibling skills. pm-claude-skills is a clean but thin template.

### Cited Findings

**vargHQ `video-script` (v1.3.2, ~20.8 KB)** — [raw SKILL.md](https://raw.githubusercontent.com/vargHQ/skills/main/video-script/SKILL.md)
- **Output:** a `script.md` file with header fields:
  - format, length, ratio (9:16), wpm, max_shot
  - facts (a facts.md file), viewer, promise, strategy, cta
- **Table:** columns are `# | time | spoken | on screen | visual | sound`, plus `## Hooks` (the 3 best of 10) and `## Sources`.
- **Rules:**
  - "One spoken line, one visual."
  - Numbers are written as spoken.
  - The hook "lands by 3 s in feeds, 5 s on YouTube".
  - On screen, the first frame shows 3–5 words, and the shot, the text and the spoken line say the same thing.
  - Open a loop and pay it off.
  - Beats are joined by "But or therefore, never 'and then'".
  - "Show it; say only what the picture can't" (draft the script as a silent film first).
  - Something new appears every 2–3 s.
  - End on the payoff, with no recap.
- **Clock table at 150 wpm:**

  | Length | Max words | Beats |
  |---|---|---|
  | 15 s | 37 | 3–4 |
  | 30 s | 75 (60–70 reads better) | 5–7 |
  | 45 s | 112 | 6–9 |
  | 60 s | 150 | 7–12 |

  On-screen text gets at least 0.33 s per word (citing the BBC subtitle guidelines).
- **Six strategies:** But/therefore, Question ladder, Problem-agitate-solve, Result first, Misconception first, What is / what could be. Each comes with a full worked table example.
- **Variations** live in reference files: demo, review, ad/UGC, social short, short-form drama/skit, improve-loop and judge.
- **Defaults to replace:** a table bans "Have you ever wondered…", "game-changer", "delve", invented stats, and similar.
- **Process:**
  - Run `python3 scripts/check_script.py`, which checks pace, hook timing, shot length, unsourced numbers and AI-sounding lines.
  - Answer a YES/NO checklist.
  - "Wait for a yes before any voice or video is generated".
- **Truth rules:** disclose paid deals, AI presenters never claim to have used the product, label AI people, and write `[TK]` instead of inventing facts.
- check_script.py imports only `json`, `re` and `sys`. There is no network or subprocess use (checked via the raw file's import lines) — [check_script.py](https://raw.githubusercontent.com/vargHQ/skills/main/video-script/scripts/check_script.py)

**social-media-skills `short-form-video-script` (v1.0.0, ~7.8 KB)** — [raw SKILL.md](https://raw.githubusercontent.com/social-media-skills/skills/main/skills/short-form-video-script/SKILL.md)
- **WATCH framework:**
  - **W:** win the first 3 s with a layered hook (visual + on-screen text + verbal), no intro or logo, and 5 hook variants.
  - **A:** arc with open loops (Hook → Body → Payoff → CTA/loop), a visual change every ~2–4 s, and every line must "grab, teach, or set up a payoff".
  - **T:** two tracks. Write the muted version first, with captions from the first word.
  - **C:** cash the promise (no bait-and-switch).
  - **H:** hold the loop by making the ending flow back to frame 1, plus one ≈2 s value CTA, never "like & subscribe".
- Target length is ~15–35 s (~75 words ≈ 30 s). The output is "three-track beats (visual + on-screen text + spoken, with shot direction)".
- Cited stats, each labelled "verify-quarterly": ~50–60% of drop-off happens in the first 3 s (OpusClip); ~80–85% of viewers watch on mute (Zebracat); view-through is ~78% on TikTok, ~73% on Shorts and ~65% on Reels (Socialinsider 2025).
- **Honesty and safety scope:** no fabricated metrics, no virality guarantee, AI disclosure, likeness/consent, YMYL (no cure claims), and injection safety.
- Depth sits in `references/the-watch-framework.md`, `references/script-anatomy-and-templates.md` (worked examples) and `references/short-form-video-script-2026-reality.md`. These were not read.

**pm-claude-skills `short-form-script` (~3.4 KB)** — [raw SKILL.md](https://raw.githubusercontent.com/mohitagw15856/pm-claude-skills/main/skills/short-form-script/SKILL.md)
- **Length:** 15–60 s. Spoken copy is ~30–45 s (≈80–120 words), with "Never pad".
- **Output:**
  - "The one takeaway".
  - A 4-column timed table (Time | Spoken | On-screen text | Visual/B-roll) with fixed rows: 0–3 s hook, 3–8 s setup, 8–25 s payoff beats, 25–35 s recap + CTA.
  - The hook line written out separately.
  - Pattern-interrupt notes.
  - A caption plus 3–6 hashtags.
  - An ordered on-screen-text list "ready to drop into CapCut".
- A 5-item quality checklist and 4 anti-patterns.
- Ends every output with a "▶ Automate" promo line for the author's ContentGoldMine repo.

**minhnv0807 `04-script-video-global` (v1.0.1, ~17.5 KB)** — [raw SKILL.md](https://raw.githubusercontent.com/minhnv0807/ai-business-skills/master/skills/en/04-script-video-global/SKILL.md)
- **Inputs:** reads `.agents/product-marketing-context-global.md` and asks up to 4 questions: product, platform/length, audience, and funnel stage (TOFU/MOFU/BOFU).
- **Five hook types,** mapped to funnel stages: Question, Number, Contrarian, POV, Result-first.
- **Fixed structure:** Hook 0–3 s (10%) → Problem/story (25%) → Solution/value (30%) → Proof (25%) → CTA (10%), with a per-length table for 15, 30, 45 and 60 s.
- **Output:** 2 A/B variants, shoot notes, captions and hashtags, and a "viral score". There is a Product mode and a Personal Brand mode.

**iart-ai `short-form-video` (v0.1.0, ~11 KB)** — [raw SKILL.md](https://raw.githubusercontent.com/iart-ai/tiktok-video-skills/main/skills/short-form-video/SKILL.md)
- Leans toward editing and production. Its "retention contract" is: one idea per video, open a loop in ~3 s and close it last, and no dead air.
- **Arc for a 20 s video:** Hook 0–1 s, Setup 1–4 s, Body 4–17 s, Payoff/loop 17–20 s. "Scale the body, never the hook."
- **Hook grammar:** open loop, direct promise, pattern interrupt, negation. The hook appears as on-screen text by frame 1.
- Pattern interrupts every ~2–4 s, 9:16 safe areas and loops.
- Cites "~87% decide inside 3 seconds" and "videos with an interrupt roughly every 4s hold ~58% vs ~41%". Neither has a source given in the excerpt read.

**vyralcontent `viral-tiktok-content` (v0.1.0, ~10.8 KB)** — [raw SKILL.md](https://raw.githubusercontent.com/vyralcontent/content-skills/main/skills/viral-tiktok-content/SKILL.md)
- Focused on the algorithm and the FYP.
- **Completion-rate gates by length:** >100% for clips under 15 s, ~70% for 15–30 s, ~50% for 30–60 s, ~40% for 60 s+.
- Saves and shares outweigh likes. Also covers trending-sound timing, duets and stitches, TikTok Shop pacing and AI disclosure.
- Says explicitly: "it does not promise virality".
- Embeds a promotional header image linking to vyralcontent.com.

**rediumvex `viral-hooks`** — [raw SKILL.md](https://raw.githubusercontent.com/rediumvex/viral-hooks-skill/main/SKILL.md)
- Hooks only. It returns 3 hooks drawn from a 100-formula `hooks-database.md` covering 10 psychology triggers, including "emotional", "story" and "confession". Hooks are kept under 12 words, and each comes with a "best for" note.

### Inferences
- Only vargHQ and social-media-skills enforce honesty (no invented facts or stats, no bait-and-switch hooks), and only vargHQ enforces it mechanically, through facts.md and the checker.
- Only vargHQ gives an exact words-to-seconds budget per length and a sound column. pm-claude-skills gives a word range. social-media-skills gives ~75 words ≈ 30 s.

### Gaps
- The social-media-skills reference files, the vargHQ `references/social.md` and `drama.md`, and the vyral sibling skills were not read.
- The iart-ai `scripts/` folder was not inspected.

## Q3. Emotional / non-commercial / social-cause content

### Takeaway
None of the skills is built specifically for social-cause or charity content. vargHQ is the best fit: its "But/therefore" and "Question ladder" structures are designed for true stories and founder/history stories, and its worked "crossed-out line" example is an emotional family story with `cta: none`. social-media-skills can route to a "storytelling" content-angle skill. minhnv, pm-claude-skills, vyral and iart are oriented toward engagement or sales.

### Cited Findings
- vargHQ lists But/therefore for "true stories, founder stories, history, anything with a plot". Its fiction example ("Grandma crossed out one line… He ate this cake every Sunday for forty years") ends with `cta: none`. It also allows "one ending action (or none, on purpose)", and has a "short-form drama or skit" variation. Rule 5 says "a value flips (doubt to proof, safe to danger)" — [vargHQ SKILL.md](https://raw.githubusercontent.com/vargHQ/skills/main/video-script/SKILL.md)
- social-media-skills reads the "content-angle skill (storytelling / educational / data-and-original-research / listicle / contrarian)" first. It includes YMYL and likeness/consent guardrails, but its metrics are framed around reach (3 s hold, AVD, replays, saves) — [social-media-skills SKILL.md](https://raw.githubusercontent.com/social-media-skills/skills/main/skills/short-form-video-script/SKILL.md)
- minhnv has a "Personal Brand" mode (trust + authority, soft CTA). Otherwise its structure is Problem → Solution (the product) → Proof → CTA ("DM us today", "Link in bio") — [minhnv SKILL.md](https://raw.githubusercontent.com/minhnv0807/ai-business-skills/master/skills/en/04-script-video-global/SKILL.md)
- pm-claude-skills is "engineered for watch-time and re-watches". Its CTA examples are follow, link in bio and comment — [pm SKILL.md](https://raw.githubusercontent.com/mohitagw15856/pm-claude-skills/main/skills/short-form-script/SKILL.md)
- rediumvex includes "emotional", "story" and "confession" hook triggers — [rediumvex SKILL.md](https://raw.githubusercontent.com/rediumvex/viral-hooks-skill/main/SKILL.md)

### Inferences
- For social-cause content, vargHQ's facts.md and "Tell the truth" rules are directly useful, because they prevent invented victim stories or statistics. Its "What is / what could be" structure also maps naturally onto a cause appeal (today's pain → what's possible → one action).

### Gaps
- No skill reviewed covers ethics specific to emotional appeals, such as dignity of subjects or avoiding poverty-porn. This would have to be added by the user.

## Q4. Strengths, weaknesses, red flags

### Takeaway
The main red flags are self-promotion in the outputs (pm-claude-skills' ContentGoldMine line, vyral's header ad, social-media-skills' WoopSocial routing), one-commit or one-day dumps (vyral, rediumvex), and three starting candidates that could not be verified at all (robcressy, clawhub, mkurman). No unsafe code was found. The one executable, vargHQ's checker, uses only the Python standard library.

### Cited Findings
- **pm-claude-skills:**
  - Strengths: concise and editor-ready, with a 4-column table and a CapCut-ready text list.
  - Weaknesses: thin (~3.4 KB), with a fixed 35 s timing grid, no word-per-second rules beyond 80–120 words, and no sound column.
  - Red flag: a mandatory "▶ Automate" promo line in every output.
  - Sources: [SKILL.md](https://raw.githubusercontent.com/mohitagw15856/pm-claude-skills/main/skills/short-form-script/SKILL.md), [commits](https://github.com/mohitagw15856/pm-claude-skills/commits/main/skills/short-form-script)
- **vargHQ:**
  - Strengths: the deepest of the set, with sourced rules (Parker & Stone, McKee, BBC, FTC), worked examples, a checker and a fact discipline.
  - Weaknesses: tied into the varg.ai 10-step AI-video pipeline (max_shot, model windows), and the repo has a low star count (56).
  - Sources: [SKILL.md](https://raw.githubusercontent.com/vargHQ/skills/main/video-script/SKILL.md), [repo](https://github.com/vargHQ/skills)
- **social-media-skills:**
  - Strengths: the best short-form-specific doctrine (muted-first, loop endings) and strong honesty rules.
  - Weaknesses: only 10 commits behind 106 skills, which suggests bulk generation. The SKILL.md body depends on references and other skills. It is a vendor funnel ("WoopSocial publishes the finished file").
  - Sources: [repo](https://github.com/social-media-skills/skills), [SKILL.md](https://raw.githubusercontent.com/social-media-skills/skills/main/skills/short-form-video-script/SKILL.md)
- **minhnv0807:** sales-funnel oriented, with an unexplained "viral score". Its README contradicts itself on the skill count (147 vs 138) — [repo](https://github.com/minhnv0807/ai-business-skills)
- **vyralcontent:** 1 commit on Jun 22, 2026, which is a snapshot dump. Its 311 stars are high for a single-commit repo. It embeds an ad banner — [commits](https://github.com/vyralcontent/content-skills/commits/main)
- **rediumvex:** hooks only, all 4 commits on one day (May 5, 2026) — [commits](https://github.com/rediumvex/viral-hooks-skill/commits/main)
- **iart-ai:** production and editing focus. It is v0.1.0 and has an uninspected `scripts/` folder, so review it before installing — [repo](https://github.com/iart-ai/tiktok-video-skills)

### Inferences
- Ranking signal: vargHQ has the most methodology, social-media-skills has the most short-form-specific doctrine, and pm-claude-skills is the simplest drop-in. Stars do not track quality here: the 56-star repo has the most rigorous skill.

### Gaps
- Install counts from every directory are not verified, because the hosts were blocked.
- Whether the skill directories flag any of these as SEO-spam listings could not be checked.

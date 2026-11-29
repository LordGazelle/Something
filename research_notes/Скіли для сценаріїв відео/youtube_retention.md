# Claude Agent Skills (SKILL.md) and open prompt frameworks for YouTube / long-form retention scripts

Checked 29 Nov 2026 (target date: November 2026). Notes on method:
- The GitHub API and direct curl to github.com were blocked in this session. All repo data comes from WebFetch of public github.com pages and raw.githubusercontent.com files.
- github.com repo pages rendered without "last commit" dates, so **no last-commit dates were verified** for any repo, apart from the README-stated dates for instructor-workflow.
- skills.sh could not be reached from this session (DNS blocked by network policy), so its install counts are **not verified directly**. Install counts below are third-party and come from search snippets only.

## Q1. Candidate list: repo URL, stars, forks, license, commits, last-commit date

### Takeaway
Three candidates have real, readable retention-focused SKILL.md content: mohitagw15856/pm-claude-skills (youtube-script-writer), AgriciDaniel/claude-youtube (script and hook sub-skills) and Jakeschincariol/youtube-agent-skill (yt-script). ailabs-393 script-writer is a generic but complete template. Several starting candidates are thin, unlocatable or not video-specific. Star counts are not a reliable ranking signal here: at least two high-star repos have only 1 commit.

### Cited Findings
**Verified repo stats**
- **mohitagw15856/pm-claude-skills**: 1.6k stars (the sponsor section says 1,608 as of 26 Nov 2026), 294 forks, MIT, 1,155 commits. Skill path: `skills/youtube-script-writer/SKILL.md`. Related skills `skills/short-form-script/SKILL.md`, `skills/youtube-script/SKILL.md` (deprecated in favour of youtube-script-writer per a search snippet) and `plugins/pm-creator/skills/youtube-script/SKILL.md` exist. — [repo](https://github.com/mohitagw15856/pm-claude-skills); [search listing](https://github.com/mohitagw15856/pm-claude-skills/blob/main/skills/short-form-script/SKILL.md)
- **AgriciDaniel/claude-youtube** (NEW, not on the starting list): 903 stars, 176 forks, 8 watchers, MIT, 14 commits, labelled "Beta", 2 open issues and 1 open PR. 14 sub-skills, including `script` and `hook`. — [repo](https://github.com/agricidaniel/claude-youtube)
- **Jakeschincariol/youtube-agent-skill** (NEW): 8.0k stars, 2.2k forks, 189 watchers, MIT, **1 commit**, 130 issues, 18 PRs. 11 skills (`/yt-script`, `/yt-package`, `/yt-edit`, `/yt-retention`, `/yt-shorts`, etc.) and 6 Python tools (`hookscore.py`, `deadair.py`, `retention.py`...). — [repo](https://github.com/jakeschincariol/youtube-agent-skill)
- **ailabs-393/ai-labs-claude-skills**: 478 stars, 119 forks, MIT, 35 commits. Skills live under `packages/skills/`, and `packages/skills/script-writer/SKILL.md` resolves. The same repo also has a `storyboard-manager` skill. — [repo](https://github.com/ailabs-393/ai-labs-claude-skills); [raw SKILL.md](https://raw.githubusercontent.com/ailabs-393/ai-labs-claude-skills/main/packages/skills/script-writer/SKILL.md); [claudeskills.info storyboard-manager](https://claudeskills.info/skills/ailabs-393/ai-labs-claude-skills/storyboard-manager/)
- **revfactory/harness-100**: 1.3k stars, 458 forks, Apache-2.0, **1 commit**. The README cites `hook-writing/skill.md` (next to `thumbnail-psychology` and a `youtube-production` orchestrator) as an example, but the harness folder that contains it was not identified. — [repo](https://github.com/revfactory/harness-100)
- **cdeistopened/skill-stack**: 31 stars, 7 forks, MIT, 8 commits. The README names 5 skills (voice-matching-wizard, transcript-polisher, image-prompt-generator, anti-ai-writing, podcast-blog-post-creator). **youtube-scriptwriting was not found** on the repo page. — [repo](https://github.com/cdeistopened/skill-stack)
- **frankxai/agentic-creator-os**: 14 stars, 6 forks, Apache-2.0 (with "historical MIT grants" noted), 187 commits. **No video-script skill was visible.** The closest match is a `modules/social-media-engine` folder. — [repo](https://github.com/frankxai/agentic-creator-os)
- **jscraik/Agent-Skills**: 10 stars, 4 forks, Apache-2.0, 934 commits. youtube-hooks-scripts **was not found**, and the guessed path `Skills/youtube-hooks-scripts/SKILL.md` returned 404. — [repo](https://github.com/jscraik/Agent-Skills)
- **auldsyababua/instructor-workflow**: 6 stars, 1 fork, license not stated, 76 commits. README dates: V2 migration completed 2025-11-20 (about 1 year old, so possibly stale). The README claims "58+ skills"; a script-writer skill was not located. — [repo](https://github.com/auldsyababua/instructor-workflow)
- **calebvbi/creator-skills-samples**: 1 star, 1 fork, CC BY 4.0, **1 commit**. The README lists long-form-script-system as "Complete YouTube script in 15 minutes — hooks, retention, CTA" and a Reels skill as "Shot-ready Reels scripts: hook, body, CTA, caption, audio". These are sample skills for a commercial "CreatorSkills" product; the SKILL.md was not read. — [repo](https://github.com/calebvbi/creator-skills-samples)
- **mamba-mental/agent-skill-manager**: the GitHub repo page returned **404** (deleted, renamed or private). playbooks.com still lists a `script-writer` under it. — [playbooks listing](https://playbooks.com/skills/mamba-mental/agent-skill-manager/script-writer)

**Other candidates found (stats not verified)**
- ViggyV/claude-skills, `.claude/skills/business-communication/video-script/SKILL.md`: suggests pattern interrupts every 30–60 s, "Loops and payoffs", "Open questions". — [search result](https://github.com/ViggyV/claude-skills/blob/master/.claude/skills/business-communication/video-script/SKILL.md)
- `script-writer` skills under jmsktm/claude-settings and eddiebe147/claude-settings are listed on skills.sh (content not read). — [skills.sh jmsktm](https://www.skills.sh/jmsktm/claude-settings/script-writer); [skills.sh eddiebe147](https://skills.sh/eddiebe147/claude-settings/script-writer)

### Inferences
- Jakeschincariol/youtube-agent-skill (8.0k stars and 2.2k forks on 1 commit) and revfactory/harness-100 (1.3k stars on 1 commit) have unusual star-to-commit profiles. These could be squashed single-commit publishes or star inflation, so treat their stars as weak ranking evidence.
- mamba-mental/agent-skill-manager is most likely an aggregator or mirror of ailabs-393's script-writer, since the skill name is identical. This is not verified, and the repo is now gone, so it should be dropped from the ranking.
- The starting list's "youtube-scriptwriting" (cdeistopened), "video-script" (frankxai) and "youtube-hooks-scripts" (jscraik) may sit in unexpanded subfolders, or may have been removed. Treat them as unverified.

### Gaps
- No last-commit dates are verified for any repo (the pages rendered without them). Stale-repo flags therefore rest only on commit counts and README dates.
- Exact folders for revfactory hook-writing, cdeistopened, frankxai and jscraik skills were not found.

## Q2. SKILL.md methodology (hooks, rehooks, open loops, structure, pacing, payoff, CTA, cue format)

### Takeaway
The most production-ready shot/cue format is in mohitagw15856 youtube-script-writer, a 3-column table of Time/Chapter | Video Cues | Audio Cues. The most rigorous retention structure is in AgriciDaniel's script sub-skill: a Grab-Promise-Stakes hook, a 60% re-hook, typed pattern-interrupt tags, a Retention Risk Map and editor notes. Jakeschincariol adds hook scoring with a Python tool.

### Cited Findings
- **mohitagw15856 youtube-script-writer** (~1,200–1,400 words)
  - Always gives 3 hook variations: Contrarian, Story, Pattern Interrupt. Title triggers are Curiosity Gap, Result-Oriented and Contrarian.
  - Structure: Hook 0:00–0:30, Stakes/Re-Hook 0:30–1:00 (a "villain" problem and a "hero" solution), 3–5 chapters each with a "micro-payoff", Payoff/Climax at 90–95%, Transition CTA in the final 5%.
  - "Suggest visual or audio changes every 4-8 seconds"; "Do not write paragraphs of dialogue without accompanying visual cues"; "No intros, no logo animation, and no generic greeting".
  - The script is a 3-column table: Time/Chapter, Video Cues (B-roll, overlays, camera), Audio Cues (VO, SFX, music).
  - Output: 3 titles, 2 thumbnail concepts, 3 hooks, the script table, and metadata.
  - No license or author line inside the file itself (the repo is MIT).
  - Internal inconsistency: the pacing rule says 4–8 s, but the quality check says every 10 s.
  - Source: [raw SKILL.md](https://raw.githubusercontent.com/mohitagw15856/pm-claude-skills/main/skills/youtube-script-writer/SKILL.md)
- **AgriciDaniel claude-youtube `sub-skills/script.md`**
  - Three-part hook: Grab (0:00–0:05, "Start mid-thought or mid-action"), Promise (0:05–0:15), Stakes (0:15–0:30). Target: over 70% retention at 30 s.
  - Structure: intro 0:30–2:00, content blocks, mid-CTA at about 25%, re-hook at about 60% ("60% mark is a common drop-off cliff. This re-hook must feel like a second hook"), outro in the final 60 s.
  - Each block ends with a micro-summary and a forward hook. Strongest points go early and late.
  - Pattern interrupts every 60–90 s, tagged [CAMERA CHANGE], [B-ROLL CUE], [GRAPHIC], [SOUND EFFECT], [UNEXPECTED STAT].
  - Outputs a Pattern Interrupt Log, a Retention Risk Map (High/Med with mitigations) and Editor Notes (pacing, sound, cut rhythm). "No 'thanks for watching' wind-down."
  - The hook sub-skill produces 5 variants (shock, problem-agitation, story, curiosity-gap, social proof) with drop-off risk ratings.
  - Sources: [raw script.md](https://raw.githubusercontent.com/AgriciDaniel/claude-youtube/main/skills/claude-youtube/sub-skills/script.md); [repo README](https://github.com/agricidaniel/claude-youtube)
- **Jakeschincariol yt-script**
  - "The first 15 seconds is the whole job."
  - Writes 5 hooks from 21 formulas in `hooks.json`, scores them with `hookscore.py` and keeps the top 2 ("Never hand over one hook"). The formula names were not visible.
  - Structure: Hook 0:00–0:15, then "the turn" 0:15–0:45, then one idea per beat, then an explicit payoff, then one ask.
  - Cues are given as `[ON SCREEN: ...]` per beat ("a talking head with nothing to look at is a podcast"). Runtime is estimated at 150 wpm.
  - Requires a voice profile at `~/.claude/youtube/voice.md`. A human gate applies: "This skill writes and you publish."
  - No mid-video rehook rule.
  - Source: [raw SKILL.md](https://raw.githubusercontent.com/Jakeschincariol/youtube-agent-skill/main/skills/yt-script/SKILL.md)
- **ailabs-393 script-writer**
  - 6 hook styles: question, bold statement, conflict, promise, shock, story.
  - Open loops via teasers, callbacks and information gaps; "every promise ... paid off".
  - Structure: hook, intro, sections (intro, explanation, example, benefit, transition), conclusion, CTA. Templates for tutorial, listicle and narrative.
  - Pattern interrupts every 30–60 s. One primary CTA.
  - Cues are bracketed inline with timestamps. Production notes cover B-roll and end screens.
  - Length guide at 150 wpm (3–5 min ≈ 450–750 words, up to 15–30 min).
  - Generic and textbook-like (sample hook: "I used to waste 3 hours every day...").
  - Source: [raw SKILL.md](https://raw.githubusercontent.com/ailabs-393/ai-labs-claude-skills/main/packages/skills/script-writer/SKILL.md)

### Inferences
- All four share one core: no intro, a hook within 15–30 s, an explicit payoff of the hook's promise, one CTA, and about 150 wpm. They differ in rigour (risk maps, scoring) and cue format (table vs bracket tags).
- Pattern-interrupt cadence ranges widely across skills (4–8 s, 30–60 s, 60–90 s). It is an opinion, not an evidence-based standard; none of the files cite retention data.

### Gaps
- The 21 hook formula names in Jakeschincariol's hooks.json were not visible. The calebvbi, revfactory hook-writing and ViggyV SKILL.md files were not read.

## Q3. Transferability to a 55-second emotional social video; strengths, weaknesses, red flags; directory install counts

### Takeaway
The best fit for a 55-second emotional piece is to take mohitagw15856's Video/Audio cue table and Story hook and combine them with Jakeschincariol's "hook opens a question the viewer can't close", "one idea per beat" and "explicit payoff". AgriciDaniel's timings (intro to 2:00, mid-CTA at 25%, interrupts every 60–90 s) are long-form specific and growth-oriented. mohitagw15856's `short-form-script` sibling skill also deserves a look.

### Cited Findings
- mohitagw15856 has a separate `short-form-script` skill in the same repo; it was not read. — [GitHub](https://github.com/mohitagw15856/pm-claude-skills/blob/main/skills/short-form-script/SKILL.md)
- calebvbi offers a "Shot-ready Reels scripts: hook, body, CTA, caption, audio" sample (paid-product sampler, CC BY 4.0, 1 star). — [repo](https://github.com/calebvbi/creator-skills-samples)
- Third-party install counts for ailabs-393 script-writer conflict by orders of magnitude. All of these come from a search-engine summary of directory pages; none were opened directly:

  | Directory | Reported installs |
  | --- | --- |
  | claudemarketplaces.com | 13 (skills.sh installs) |
  | explainx.ai | 7 |
  | remoteopenclaw.com | 1K |
  | crossaitools.com | 1.4k |

  The "~1.7k installs" figure in the brief was **not verified**. — [claudemarketplaces](https://claudemarketplaces.com/skills/ailabs-393/ai-labs-claude-skills/script-writer); [crossaitools](https://crossaitools.com/skills/ailabs-393/ai-labs-claude-skills/script-writer); [remoteopenclaw](https://www.remoteopenclaw.com/skills/ailabs-393/ai-labs-claude-skills/script-writer); [explainx](https://explainx.ai/skills/ailabs-393/ai-labs-claude-skills/script-writer)
- The ailabs-393 script-writer is mirrored across many directories: claudeskills.info, playbooks.com, smithery, claude-plugins.dev, awesomeskills.dev, and skills.sh with an "agent trust hub" security page. — [playbooks](https://playbooks.com/skills/ailabs-393/ai-labs-claude-skills/script-writer); [skills.sh security](https://skills.sh/ailabs-393/ai-labs-claude-skills/script-writer/security/agent-trust-hub)

### Inferences
**Transferability to a 55-second emotional video:**
- **mohitagw15856**: high for format (shot table, Story hook, micro-payoff, no-intro rule). Its timings must be compressed: hook ≤3 s, re-hook around 15 s, payoff around 45–50 s.
- **Jakeschincariol**: medium-high. The beat logic and a hook that opens a question fit emotion well. Weaknesses: it depends on a voice-profile file and Python scoring, and the scoring is likely tuned for click hooks.
- **AgriciDaniel**: low as written. It is a long-form growth playbook (CTAs, end screens). Its Retention Risk Map idea is transferable.
- **ailabs-393**: medium-low. It is a generic tutorial/listicle orientation with minimal emotional-arc guidance.

**Red flags:**
- Jakeschincariol: 1 commit against 8.0k stars and 2.2k forks.
- revfactory: 1 commit and a skill location that could not be found.
- mamba-mental: 404.
- calebvbi: a commercial sampler.
- cdeistopened, frankxai, jscraik: the claimed skills were not found.
- instructor-workflow: last README date Nov 2025, no license.
- mohitagw15856: the internal 4–8 s vs 10 s inconsistency, and the deprecated duplicate youtube-script skill.

**Ranking suggestion (for a 55-second emotional use case, by methodology quality):**
1. mohitagw15856 youtube-script-writer, plus its short-form-script sibling
2. AgriciDaniel script and hook (as a structure reference)
3. Jakeschincariol yt-script
4. ailabs-393 script-writer
5. The rest (unverified or thin)

### Gaps
- skills.sh, skillsmp.com, tessl.io and claudepluginhub.com install counts were not checked directly (skills.sh is blocked by the session network policy). No install counts were found for mohitagw15856, AgriciDaniel or Jakeschincariol.
- Whether any skill explicitly handles an emotional arc (vulnerability, tension, release) rather than information delivery was not found in any SKILL.md read.

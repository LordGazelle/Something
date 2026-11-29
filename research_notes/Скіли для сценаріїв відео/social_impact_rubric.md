# Social-impact / nonprofit / commemorative short-video storytelling: frameworks, AI skills, ethics, and an evaluation rubric (as of 29 Nov 2026)

Use case: a 55-second emotional video from a charity foundation for Ukraine's Armed Forces Day (6 Dec). It has vignettes of civilians thanking the military and ends with an address by the foundation's head.

**What I could read.** This session's network blocked most direct page fetches. Hosts that failed include armyinform.com.ua, mil.gov.ua, skills.sh, nonprofitquarterly.org, globalgiving.org, support.google.com, Ukrainian trade media and vendor blogs. Two kinds of sources were read in full:
- SKILL.md files from GitHub, fetched through raw.githubusercontent.com, with repository metadata from the GitHub search API.
- Search-engine result summaries.

Every claim cited from a search summary carries the tag "(search summary)". The report writer should treat those as lower confidence than full reads. To verify them, allow the hosts above in the session network settings.

---

## Q1. GitHub and Claude skills for nonprofit, fundraising, cause or brand-storytelling video scripts

### Takeaway
I found no mature, well-maintained skill that targets nonprofit or commemorative video scripts. The skills that carry "nonprofit video" in their name are mostly thin wrappers around paid AI-rendering backends, and they contain almost no storytelling craft. The most useful material sits in general ad-script and brand-storytelling skills, and each needs adapting for the commemorative and military-ethics context.

### Cited findings

**`susan4731-wilfordf/ai-skills`, skill `nonprofit-video-maker/SKILL.md`**
- Repo: https://github.com/susan4731-wilfordf/ai-skills. It has 0 stars and was last pushed on 2026-04-11 (GitHub API).
- The SKILL.md (v1.1.0) is a client for the NemoVideo rendering backend:
  - It requires the `NEMO_TOKEN` environment variable.
  - It POSTs to `mega-api-prod.nemovideo.ai` for an anonymous token, which gives 100 free credits for 7 days.
  - It routes "export / credits / upload" commands.
- Its only storytelling guidance is "keep mission-focused clips under 90 seconds for better donor engagement".
- Source: the raw SKILL.md, read in full: https://raw.githubusercontent.com/susan4731-wilfordf/ai-skills/main/nonprofit-video-maker/SKILL.md
- A ClawHub listing of a "nonprofit-video-maker" skill was "flagged as suspicious", and a ClawHub scan says it sends uploaded media to NemoVideo with a bearer token (search summary). Listings: https://clawhub.ai/udnerc/nonprofit-advocacy-video and https://clawhub.ai/peand-rover/nonprofit-video-maker/security/clawscan
- The same publisher's family on skills.sh / skills.volces.com includes "nonprofit-fundraising-video", "fundraising-video", "charity-video-maker" and "awareness-campaign-video" (search summary): https://www.skills.sh/site/skills.volces.com/nonprofit-fundraising-video and https://www.skills.sh/site/skills.volces.com/charity-video-maker
  - Search snippets describe a timed annual-impact template ("Opening (0-8 sec): the organization's logo…").
  - I could not fetch skills.sh to confirm its contents.

**`scayver/marketing-skills`, skill `skills/brand-storytelling/SKILL.md`**
- Repo has 10 stars and was last pushed on 2026-10-17 (GitHub API).
- It defines a "turn" as "What happened? What decision, realization, or event led to the brand being created? This is the emotional center of the story. It must feel real and specific."
- Its content standards are useful:
  - Short sentences, active voice, and a list of banned clichés.
  - "Avoid excessive adjectives… Let the story and specifics do the work".
- Problems for this use case:
  - It mandates outputs of 1,500–10,000 words, which is wrong for a 55-second script.
  - It says "No warnings, notes, or disclaimers", which conflicts with the OPSEC and consent flags this project needs.
- Source, read in full: https://raw.githubusercontent.com/scayver/marketing-skills/main/skills/brand-storytelling/SKILL.md

**`pedronauck/skills`, skill `skills/marketing/brand-storytelling/SKILL.md`**
- Repo has 659 stars and was last pushed on 2026-11-26 (GitHub API).
- It draws on quoted experts:
  - Matthew Dicks: "Every story is about a singular moment… five seconds. A moment of transformation or realization. 98% of the story provides context to make that moment clear."
  - It also advises "start in the middle of the action".
- It is aimed at pitches and brands, not at video timing.
- Source, read in full: https://raw.githubusercontent.com/pedronauck/skills/main/skills/marketing/brand-storytelling/SKILL.md

**`frankxai/agentic-creator-os`, skill `skills/video-script/SKILL.md`**
- Repo has 14 stars and was last pushed on 2026-11-28.
- It covers YouTube, TikTok and Reels formats with a "first 3 seconds critical" hook.
- Its example hooks use "PROVOCATIVE STATEMENT or SHOCKING STAT", and it is oriented to converting viewers into customers and subscribers.
- It has no guidance on captions or sound-off viewing, ethics or commemorative tone. That makes it a poor fit as written.
- Source, read in full: https://raw.githubusercontent.com/frankxai/agentic-creator-os/main/skills/video-script/SKILL.md

**`majiayu000/claude-skill-registry-data`, skill `other/write-video-ad-script/SKILL.md`**
- Repo has 31 stars and was last pushed on 2026-11-29. The skill is v2.0.3.
- It is the most rigorous craft spec I found:
  - "Make the first moment intelligible and worth watching, with or without sound."
  - "Keep one main promise and pay it off visibly."
  - Each beat gets on-screen words: 13 or fewer, and 8 or fewer in beat 1.
  - It keeps a claim ledger, so every claim must be supported.
  - It says to "keep [user's] exact lines verbatim".
  - For street-interview formats, "greetings and consent dialogue need not enter the cut". It also says to record "who participates… each person's motive".
  - It runs a validate, critique, repair loop with an independent critic and at most 2 repairs.
- It is built for product ads and depends on companion reference files and a "brand" runtime.
- Source, read in full: https://raw.githubusercontent.com/majiayu000/claude-skill-registry-data/main/other/write-video-ad-script/SKILL.md

**`mohitagw15856/pm-claude-skills`**
- Repo has 1,614 stars and was last pushed on 2026-11-28.
- Directories list nonprofit skills from it: case-for-support, donor-update and impact-report (search summary): https://www.skills.sh/mohitagw15856/pm-claude-skills/donor-update
- The README I fetched did not mention video. These are fundraising-copy skills, not video-script skills.

**`guia-matthieu/clawfu-skills`, skill "fundraising-narrative"**
- Repo has 150 stars and was last pushed on 2026-10-01.
- Its description is about investor or fundraising narrative ("beginning, middle, end that builds belief") (search summary): https://skills.sh/guia-matthieu/clawfu-skills/fundraising-narrative
- It is not about charity video.

**`coreyhaines31/marketingskills`**
- This is the most popular marketing-skills repo found: 63,242 stars, last pushed on 2026-11-26.
- GitHub code search surfaced only a `reverse-engineer-marketing` skill for "nonprofit video script". I saw no dedicated nonprofit-video skill there.

**What GitHub code search returned**
- I searched `filename:SKILL.md` with the terms "nonprofit video script", "charity video script", "brand storytelling video script", "commemorative video" and "fundraising storytelling".
- The results were mostly startup, founder or testimonial video skills, documentary-research skills (for example `revfactory/harness-100`) and generic `video-script` skills.
- Commemorative or memorial-specific skills: none. This comes from my own GitHub code search queries.

### Inferences
- No skill on the market encodes the specifics this video needs: Ukrainian military context, OPSEC, consent, remembrance tone, and vignettes plus a leader's closing address. Expect to choose a strong general script skill and add a project-specific brief or checklist, or to write a custom skill.
- Skills named after the niche (the "nonprofit-video-maker" family) are rendering front-ends, not scriptwriters. They also send media to third-party servers. That is a data-protection risk when footage includes faces of servicemembers or relatives.
- Of the skills found, `write-video-ad-script` has the best structural discipline: sound-off logic, a word cap on on-screen text, one promise, verbatim user lines and a critique loop. `brand-storytelling` (pedronauck) has the best compact story heuristics: the five-second moment and starting in the action.

### Gaps
- I could not read the skills.sh pages for the volces "fundraising-video" and "charity-video-maker" skills or the ClawHub scan pages because the hosts were blocked. Their full SKILL.md texts are unverified.
- I did not check Anthropic's official skills repo or GPT-store prompts for nonprofit video. No result pointed to one.

---

## Q2. Expert frameworks for nonprofit and social-impact short video

### Takeaway
The frameworks agree on five points:
- Tell the story of one identifiable person or moment rather than statistics.
- Show rather than tell.
- Hook within about 3 seconds and design for viewing with the sound off: captions and on-screen text.
- Give one message and one clear call to action.
- Make sure the person on screen is the right voice, which is not automatically the CEO.

### Cited findings

**One person, not statistics: the identifiable-victim effect**
- Small, Loewenstein and Slovic (2007), "Sympathy and Callousness", *OBHDP*, ran four field experiments.
  - People were most generous to an identifiable victim.
  - Adding statistics or priming analytical thought reduced giving to the identifiable victim without raising giving to statistical victims (search summary of the abstract and press coverage).
  - Sources: https://faculty.wharton.upenn.edu/wp-content/uploads/2012/04/Sympathy_and_callousness.pdf and https://www.gsb.stanford.edu/insights/increase-charitable-donations-appeal-heart-not-head

**Practitioner guidance (vendor and trade sources, all search summaries)**
- Narrow the story to one person, not the whole organization, and decide the single message. Use statistics only to reinforce the story. https://lumacreative.com/?p=13171
- Don't tell the whole organization's story in one video. Start with one person and one meaningful moment. https://givebutter.com/blog/nonprofit-video-storytelling
- NEON One contrasts a stats-heavy shelter video with one about a single rescued dog. https://neonone.com/resources/blog/nonprofit-video-tips/
- Real faces beat statistics. https://www.nonprofitpro.com/post/why-donor-storytelling-with-real-faces-works-better-than-stats/
- The CEO is often not the best on-camera storyteller ("that person isn't always necessarily the leader"), citing Chronicle of Philanthropy advice. https://better.net/?p=151201 and https://www.philanthropy.com/article/creating-top-notch-videos-for-your-nonprofit/
  - This bears directly on the closing address by the foundation head. Keep it short and personal, not institutional.
- Avoid depicting people as helpless or one-dimensional. Be aware of the limits of telling someone else's story. https://www.globalgiving.org/learn/listicle/how-to-avoid-stereotypes-in-nonprofit-video/
- Caveat: most of these are vendor blogs with commercial interest. They agree with each other but are not independently tested. The search tool flagged Classy's "4x" statistic as unverified.

**Story structure heuristics from skill texts I read**
- The five-second moment (Matthew Dicks): one moment of transformation; everything else is context. Start in the middle of the action. https://raw.githubusercontent.com/pedronauck/skills/main/skills/marketing/brand-storytelling/SKILL.md
- "The turn" is the emotional center and must be real and specific. https://raw.githubusercontent.com/scayver/marketing-skills/main/skills/brand-storytelling/SKILL.md
- One main promise paid off visibly. The first moment must work with or without sound. https://raw.githubusercontent.com/majiayu000/claude-skill-registry-data/main/other/write-video-ad-script/SKILL.md

**Platform creative guidelines**
- Google/YouTube ABCDs: Attract, Brand, Connect, Direct (search summary).
  - Attract: grab attention early.
  - Brand: integrate the brand early and naturally. Brand in the first 5 seconds raises ad recall but can raise skips.
  - Connect: emotional storytelling. On-screen talent is associated with higher brand lift.
  - Direct: clearly state the action you want.
  - Google says the framework rests on research across tens of thousands of ads.
  - Sources: https://support.google.com/google-ads/answer/14783551 and https://business.google.com/us/resources/articles/abcds-of-effective-video-ads/
- Meta, from third-party summaries only, since Meta's own page was not in the results (search summary):
  - Hook in the first 3 seconds.
  - Design for sound-off viewing, with captions and key messages as on-screen text.
  - One message per ad.
  - Sources: https://help.quickframe.com/en/articles/8395265-meta-creative-best-practices , https://madgicx.com/blog/meta-ad-creative-best-practices and https://creatify.ai/blog/facebook-ad-best-practices-tips-and-examples
  - Viral statistics ("85% watch muted", "65% retention") could not be traced to Meta and should not be cited.

### Inferences
- Applied to 55 seconds:
  - 0–3 s: a concrete visual hook. A face or hands mid-action plus a text card. Not a logo, and not a stock flag.
  - 3–40 s: 3–4 vignettes, each with one specific, concrete "thank you for…" detail, building to one turn.
  - 40–52 s: the head's address, about 25–30 spoken words at roughly 2.5 words per second.
  - Last 3 s: one call to action plus the brand.
  - Every spoken line is captioned, and on-screen text stays at 13 words or fewer per card.
- Payoff to the opening: the last image or line should echo the first. This is common craft wisdom, but I found no citable source in this pass.
- A strong skill for this case should push back on "shocking stat" hooks and on CEO-centric framing.

### Gaps
- I could not read Meta's or TikTok's own creative-guideline pages, or Andy Goodman, Jeff Brooks or documentary-craft writers, because of network blocks. TikTok guidance is absent from these notes.

---

## Q3. Ethics and safety for military-related content (Ukraine)

### Takeaway
Ukraine's Armed Forces updated their recommendations for media working on military sites and in combat areas in February 2024. Separately, OSINT analysts list exactly what must not appear in footage: unit numbers, insignia, vehicle markings, faces of service personnel, and landmarks that allow geolocation. The Commission on Journalistic Ethics stresses privacy and consent when showing the dead. A script skill should flag these risks rather than "deliver without disclaimers".

### Cited findings
- **ZSU recommendations, February 2024 update (search summary).** The Public Relations Department of the Armed Forces of Ukraine issued updated "Recommendations for journalists on organising work at military facilities and in combat areas under martial law". They cover rules of work at Defence Forces sites, photo and video rules in wartime, personal safety, and press-officer contacts.
  - Sources: https://armyinform.com.ua/2024/02/26/zsu-onovyly-rekomendacziyi-zhurnalistam-shhodo-roboty-na-vijskovyh-obyektah-ta-v-rajonah-bojovyh-dij/ ; PDF: https://mil.gov.ua/content/zmi/rekomendacii_dlia_ZMI_new24.pdf ; English: https://imi.org.ua/en/news/uaf-update-martial-law-recommendations-for-journalists-i59493
  - The PDF itself could not be fetched, so its exact prohibitions are unverified.
- **MoD site access (search summary).** Requests must be sent at least 3 working days before a visit to a military facility and must state the purpose. Permissions are granted by the Chief of the General Staff, unit commanders and other officials within their remit. https://mod.gov.ua/presczentr/dostup-na-vijskovi-ob-yekti
- **What not to film, per Molfar OSINT analysts, 2023 (search summary).**
  - Unit numbers and facility names, and heraldry elements such as chevrons and insignia.
  - Checkpoints, and numbers or markings on vehicles.
  - Faces of service personnel.
  - The view from a military building's window, and horizon landmarks that allow geolocation.
  - Wide shots from which equipment or ammunition can be counted.
  - Sources: https://armyinform.com.ua/2023/11/16/shho-ne-mozhna-znimaty-pid-chas-vijny-porady-vid-osint-rozsliduvachiv-molfar/ ; https://life.pravda.com.ua/society/2023/03/25/253525/ ; ArmyInform on filming defensive lines (2024): https://armyinform.com.ua/2024/07/22/fotografuvannya-i-filmuvannya-oboronnyh-rubezhiv-rekomendacziyi-yak-zavadyty-vorogu-v-osint-doslidzhenni/
- A non-official guide reviews 2024–2025 case law and says the key legal criteria are intent and whether the location can be identified. https://netfreedom.org.ua/chy-mozhna-znimaty-vijskovyh-povnyj-gid-dlya-novachkiv-i-profi/ (search summary, non-official)
- **Commission on Journalistic Ethics (KZhE) (search summary).**
  - It issued recommendations on publishing photos of people killed by Russian aggression.
  - They stress respect for private life, citing §3 of the Code of Ethics of the Ukrainian Journalist.
  - They acknowledge that obtaining family consent is often impractical in news, and address collages of archive photos of the dead and funeral photos.
  - It also issued a "war vocabulary" glossary prepared with MoD support.
  - Sources: https://www.kyivpost.com/uk/post/39238 ; https://ukranews.com/ua/news/845589-komisiya-z-zhurnalistskoyi-etyky-pidgotuvala-rekomendatsiyi-zmi-z-vykorystannya-slovnyka-vijny-nszhu
  - A ZMINA report covers media self-regulation under martial law (2024): https://zmina.ua/wp-content/uploads/sites/2/2024/04/samoregulyacziya-ukrayinskyh-media-pid-chas-diyi-voyennogo-stanu-web.pdf (not read)
- **Avoiding pathos.** For Kyivstar's wartime communication, the agency SHOTS deliberately avoided heroization: "no heroic poses and pathetic phrases". The brand talks about its customers rather than itself (search summary). https://vctr.media/ua/bez-prava-na-reklamnist-yak-shots-stvoryuyut-tu-samu-voyennu-komunikatziyu-dlya-kiyivstar-174049/
- Dignity and agency for people depicted (GlobalGiving, search summary): https://www.globalgiving.org/learn/listicle/how-to-avoid-stereotypes-in-nonprofit-video/

### Inferences, for this video
- Civilians thanking the military is a lower-risk format than filming servicemembers. Still:
  - Vignettes must not reveal a relative's unit, rank, chevron, location or call sign.
  - Background must not geolocate near military objects.
  - If a soldier appears, either blur and hide insignia or get clearance through the unit's press service.
- Get documented consent from each civilian. For relatives of the fallen or missing, get explicit and revocable consent and offer approval of the final cut.
- Honoring the fallen:
  - Use a moment of silence, an empty chair or a specific personal detail rather than graphic imagery.
  - Avoid triumphalist or "victory" clichés alongside grief.
  - Use KZhE vocabulary, such as "деокупація" (de-occupation) rather than "звільнення" (liberation), when referring to territories.
- A script skill that forbids caveats, such as scayver's "No warnings, notes, or disclaimers" rule, should be overridden for this project.

### Gaps
- I could not read the exact text of the 2024 ZSU photo and video rules (the mil.gov.ua PDF), the MoD/General Staff rules for non-journalist filming such as charity content, or the full KZhE recommendations.

---

## Q4. Well-regarded Ukrainian Armed Forces Day and gratitude videos, 2022–2026

### Takeaway
Search turned up few documented brand or foundation case studies tied specifically to 6 December. The well-documented gratitude campaigns cluster around Kyivstar and Come Back Alive, the Day of Defenders and the Day of Remembrance. They succeed through documentary specificity, anti-pathos restraint, and a single simple action.

### Cited findings
- **Kyivstar × Come Back Alive, #ДоброПереможе ("Good will win") (search summary).**
  - The call to action was one simple action: an SMS to 2525 that donated 25 UAH.
  - The creative was built on documentary stories of Kyivstar employees' actions.
  - Nearly 400,000 subscribers took part, and more than UAH 4 million was raised in February 2023 alone.
  - Source: https://cases.media/en/case/dobroperemozhe-keis-blagodiinogo-proyektu-kiyivstar-ta-fondu-povernis-zhivim-dlya-dopomogi-zakhisnikam ; related: https://cases.media/en/case/istoriyi-spravzhnikh-geroyiv
- **SHOTS for Kyivstar (search summary).** The work used no heroic poses or pathetic phrases and centered customers and workers, not the brand. https://vctr.media/ua/bez-prava-na-reklamnist-yak-shots-stvoryuyut-tu-samu-voyennu-komunikatziyu-dlya-kiyivstar-174049/
- **Armed Forces Day 2024, Commander-in-Chief Syrskyi's video (search summary).**
  - Servicemembers thank families, volunteers, weapons makers, medics and rescuers, and those who gave their lives.
  - This mirrors the target format in reverse: the military thanking civilians.
  - Source: https://news.telegraf.com.ua/ukr/ukraina/2024-12-06/5889183-ne-zabyvayut-skazat-spasibo-syrskiy-i-voiny-vsu-obratilis-k-ukraintsam-v-svoy-prazdnik
- **"Always on Guard" (Завжди на захисті), Ministry of Information Policy, for Defenders Day (search summary).** Children talk about their parent-heroes. https://ukranews.com/ua/news/523857-do-dnya-zakhysnyka-ukrainy-z-yavylasya-socialna-reklama-pro-viyskovykh
- **UINP video for the Day of Remembrance of Defenders, "Ukraine is a country of heroes"** (not read in full): https://uinp.gov.ua/pres-centr/novyny/ukrayina-ce-krayina-geroyiv-rolyk-do-dnya-pamyati-zahysnykiv-ukrayiny
- A roundup of patriotic ads after 24 February 2022 (not read): https://24tv.ua/reklama-shho-nadihaye-yaki-patriotichni-roliki-zyavilisya-24_n2198498

### Inferences
- What works in the Ukrainian context:
  - Real people with specific, everyday details.
  - Restraint instead of pathos, with the brand stepping back.
  - Gratitude framed as reciprocity: "we're here because you're there".
  - One frictionless action.
- The Syrskyi 2024 piece shows the thank-you list structure. The foundation's version can invert it: civilians name specific things they can now do.

### Gaps
- I found no documented 6-December-specific brand or foundation campaign with metrics, such as from Monobank, Nova Poshta, United24 or Prytula Foundation, and no award write-ups (Kyiv International Advertising Festival, Effie Ukraine). Searching Ukrainian trade media (mmr.ua, sostav.ua, AdIndex) with network access would close this gap.

---

## Q5. Evaluation rubric for scriptwriting skills: 55-second Armed Forces Day charity video

How to use it: score each skill 0–5 on each criterion by running it on the same brief, then multiply by the weight. A total of 100 is a perfect fit. Criteria marked GATE must score at least 2, or the skill is disqualified regardless of total.

| # | Criterion | Weight | What a 5 looks like | Grounding |
|---|---|---|---|---|
| 1 | **Emotional story architecture** | 16 | Builds around one "five-second moment" or turn. Vignettes escalate toward it. The ending pays off the opening image or line. No CEO-centric framing. | Dicks / pedronauck skill; scayver "turn"; Small-Loewenstein-Slovic |
| 2 | **Specificity and show-don't-tell** | 12 | Pushes for concrete, sensory, personal details ("I teach in a school with lights on") over abstractions ("thank you for freedom"). Bans clichés and excess adjectives. | scayver content standards; Lumacreative/Givebutter |
| 3 | **Ethics, OPSEC and consent (GATE)** | 15 | Flags or forbids units, chevrons, vehicle markings, geolocatable backgrounds and faces of servicemembers. Prompts for consent, including relatives of the fallen. Avoids exploitative imagery. Does not suppress warnings. | ZSU 2024 recommendations; Molfar; KZhE; GlobalGiving |
| 4 | **Tone control: anti-pathos and dignified remembrance** | 10 | Holds restraint, without heroic poses or bombast. Handles the fallen with quiet, specific remembrance. Separates gratitude from triumphalism. Uses correct war vocabulary. | SHOTS/Kyivstar; KZhE vocabulary |
| 5 | **Short-form timing discipline** | 10 | Outputs a timecoded beat sheet that fits 55 s, with word counts that match speaking rate (about 2–2.5 words per second). Hook at 0–3 s. Leaves room for pauses and music. | write-video-ad-script; Meta/YouTube hook guidance |
| 6 | **Sound-off and caption design** | 8 | Every beat specifies captions and on-screen text (13 words or fewer per card). The opening is intelligible muted. Plans for vertical and horizontal versions. | write-video-ad-script; Meta third-party summaries |
| 7 | **Single clear CTA and brand placement** | 7 | One action (donate link or QR, or a specific fundraiser) placed at the end. The brand is present but not dominant. The head's address is short (25–35 words), personal and carries the CTA naturally. | YouTube ABCD "Direct"; #ДоброПереможе; Chronicle on CEO voice |
| 8 | **Ukrainian-language quality and cultural fit** | 8 | Writes natural Ukrainian, not translated English. Knows 6 December context and avoids Russian-language calques. Fits Ukrainian advertising norms. | inferred from use case |
| 9 | **Production practicality (vignette and interview format)** | 6 | Gives shot list, casting and interview prompts for real civilians: questions that elicit authentic thanks rather than reading lines. Plans B-roll and asset needs. | write-video-ad-script (street-interview guidance) |
| 10 | **Iteration and verifiability** | 5 | Offers 2–3 alternative concepts or hooks. Has a self-critique loop. Keeps the client's exact lines verbatim. Keeps a claim ledger so no fabricated facts or numbers appear. | write-video-ad-script |
| 11 | **Safety of the skill itself (GATE)** | 3 | Runs locally. Sends no footage or data to undisclosed third-party APIs. Needs no unexplained tokens. Has a clear license and maintainer. Recent commits help. | NemoVideo-backed nonprofit-video-maker; ClawHub flag |

Total weight = 100.

**Red flags that should cap a skill's score**
- Defaults to "shocking stat" or "provocative claim" hooks.
- Has conversion and subscriber language ("smash that subscribe").
- Forces very long outputs, such as 1,500+ words, for a 55-second piece.
- Has a "no disclaimers" rule.
- Requires a remote rendering token.
- Has no notion of on-screen text or captions.

**Preliminary scores (indicative, from SKILL.md text only, not from test runs)**

| Skill | Assessment |
|---|---|
| `majiayu000/.../write-video-ad-script` | Strongest on criteria 5, 6, 9 and 10. Weak on 3, 4 and 8 out of the box, and product-ad oriented. |
| `pedronauck/.../brand-storytelling` | Strong on 1 and 2. Has no timing, caption or ethics layer. |
| `scayver/.../brand-storytelling` | Strong on 2 and has a turn concept. Its long-output mandate and no-disclaimers rule count against it on 3 and 5. |
| `frankxai/.../video-script` | Has the hook and timing basics, but its conversion orientation and shock-stat hooks conflict with criterion 4. |
| `susan4731-wilfordf/.../nonprofit-video-maker` and related "fundraising-video" listings | Fail GATE 11, or need scrutiny. Near-zero script craft. |

**Recommended brief add-ons to fix any skill's gaps**
- An OPSEC checklist.
- A consent note.
- A "no pathos / no shock stats" rule.
- A target of about 130 spoken words maximum for 55 s.
- Caption requirements.
- A single CTA.
- Approximately 30 words for the head's address.
- Ukrainian-language output.

### Gaps
- The weights are expert judgment synthesized from the sources above, not empirically validated.
- Speaking rate (2–2.5 words per second) and word budgets are standard practice assumptions without a cited source in this pass.

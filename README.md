# Skills-Repository

A curated library of [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code) extracted from the Auto-Build initiative. 
Each skill is a self-contained directory with a `SKILL.md` defining when Claude should invoke it, plus any supporting `references/`, `evals/`, or scripts.

**Total skills:** 59  
**Top-level categories:** 2 (`marketing-growth/`, `video-production/`)  
**Conventions:** every leaf folder is one skill. Every skill has a `SKILL.md` with YAML frontmatter (`name`, `description`).

## Repository structure

```
Skills-Repository/
├── marketing-growth/
│   ├── acquisition/   (9 skills)
│   ├── analytics/   (1 skill)
│   ├── content/   (4 skills)
│   ├── conversion/   (7 skills)
│   ├── creative/   (6 skills)
│   ├── distribution/   (2 skills)
│   ├── lead-gen/   (2 skills)
│   ├── outreach/   (4 skills)
│   ├── research/   (6 skills)
│   ├── retention/   (4 skills)
│   └── sales/   (2 skills)
├── video-production/
│   ├── audio/   (1 skill)
│   ├── design/   (2 skills)
│   ├── editing/   (4 skills)
│   ├── generation/   (3 skills)
│   └── infrastructure/   (2 skills)
```

## Top-level categories

### [`marketing-growth/`](marketing-growth/) (47 skills)

47 skills spanning the full marketing funnel — acquisition, conversion, retention, content, research, sales, and creative. Curated from the SATED product wedge build.

| Category | Skills | What it covers |
|---|---|---|
| [`acquisition/`](marketing-growth/acquisition/) | 9 | Bringing new users to the product — paid ads, SEO (traditional + AI), app store optimization, partnerships, and directory distribution. |
| [`analytics/`](marketing-growth/analytics/) | 1 | Measurement and tracking infrastructure — GA4, GTM, conversion tracking, event taxonomies, attribution. |
| [`content/`](marketing-growth/content/) | 4 | Content production and editorial — copywriting, copy editing, strategy, and product marketing context. |
| [`conversion/`](marketing-growth/conversion/) | 7 | Turning visitors into signups and signups into paying customers — landing pages, pricing, popups, paywalls, signup flows, site architecture. |
| [`creative/`](marketing-growth/creative/) | 6 | Visual asset creation — AI image and video generation tools (Higgsfield, Flux, Veo, Sora, Remotion, etc.). |
| [`distribution/`](marketing-growth/distribution/) | 2 | Getting attention at moments of high leverage — launch playbooks and social-platform content. |
| [`lead-gen/`](marketing-growth/lead-gen/) | 2 | Capturing emails through valuable giveaways — gated downloadable lead magnets and interactive free tools. |
| [`outreach/`](marketing-growth/outreach/) | 4 | Direct outbound to prospects — cold email, lifecycle email automation, SMS sequences, prospect list-building. |
| [`research/`](marketing-growth/research/) | 6 | Understanding the market and the customer — competitor intel, customer interviews, marketing psychology, ideation, and full marketing plans. |
| [`retention/`](marketing-growth/retention/) | 4 | Keeping customers engaged and reducing churn — onboarding, referrals, community, save offers and dunning. |
| [`sales/`](marketing-growth/sales/) | 2 | Sales-side enablement — pitch decks, one-pagers, objection handling, plus revenue operations and lead routing. |

### [`video-production/`](video-production/) (12 skills)

12 skills for AI-assisted video and audio production — generation, editing, audio synthesis, GPU infrastructure, and design.

| Category | Skills | What it covers |
|---|---|---|
| [`audio/`](video-production/audio/) | 1 | Voice, sound effects, and music — ElevenLabs TTS and audio synthesis. |
| [`design/`](video-production/design/) | 2 | Frontend design quality and the high-level autonomous video toolkit entry point. |
| [`editing/`](video-production/editing/) | 4 | Composing, transforming, and rendering finished video — Remotion, MoviePy, FFmpeg. |
| [`generation/`](video-production/generation/) | 3 | Synthesizing new media from prompts or reference inputs — LTX-2 video, Qwen-Image-Edit, ACE-Step music. |
| [`infrastructure/`](video-production/infrastructure/) | 2 | Compute and capture infrastructure for production pipelines — RunPod serverless GPUs and Playwright screen recording. |

## How to use a skill

Each skill folder follows the Claude Code skill convention. To use one with Claude Code:

1. Copy the entire skill folder (e.g. `marketing-growth/conversion/cro/`) into your project's `.claude/skills/` directory, or into the user-scope `~/.claude/skills/` directory.
2. Restart Claude Code so the skill is discovered.
3. Invoke it via the `Skill` tool, or let Claude auto-invoke when the trigger phrases in the skill's frontmatter `description` match your request.

## Full skill index

| Skill | Category | Description |
|---|---|---|
| [ad-creative](marketing-growth/acquisition/ad-creative/) | `marketing-growth/acquisition` | When the user wants to generate, iterate, or scale ad creative â€” headlines, descriptions, primary text, or full ad variations â€” for any paid advertising pla... |
| [ads](marketing-growth/acquisition/ads/) | `marketing-growth/acquisition` | When the user wants help with paid advertising campaigns on Google Ads, Meta (Facebook/Instagram), LinkedIn, Twitter/X, or other ad platforms. |
| [ai-seo](marketing-growth/acquisition/ai-seo/) | `marketing-growth/acquisition` | When the user wants to optimize content for AI search engines, get cited by LLMs, or appear in AI-generated answers. |
| [aso](marketing-growth/acquisition/aso/) | `marketing-growth/acquisition` | When the user wants to audit or optimize an App Store or Google Play listing. Also use when the user mentions 'ASO audit,' 'app store optimization,' 'optimize m... |
| [co-marketing](marketing-growth/acquisition/co-marketing/) | `marketing-growth/acquisition` | When the user wants to find co-marketing partners, plan joint campaigns, or brainstorm partnership opportunities. |
| [directory-submissions](marketing-growth/acquisition/directory-submissions/) | `marketing-growth/acquisition` | When the user wants to submit their product to startup, SaaS, AI, agent, MCP, no-code, or review directories for backlinks, domain rating, and discovery. |
| [programmatic-seo](marketing-growth/acquisition/programmatic-seo/) | `marketing-growth/acquisition` | When the user wants to create SEO-driven pages at scale using templates and data. Also use when the user mentions "programmatic SEO," "template pages," "pages a... |
| [schema](marketing-growth/acquisition/schema/) | `marketing-growth/acquisition` | When the user wants to add, fix, or optimize schema markup and structured data on their site. Also use when the user mentions "schema markup," "structured data,... |
| [seo-audit](marketing-growth/acquisition/seo-audit/) | `marketing-growth/acquisition` | When the user wants to audit, review, or diagnose SEO issues on their site. Also use when the user mentions "SEO audit," "technical SEO," "why am I not ranking,... |
| [analytics](marketing-growth/analytics/analytics/) | `marketing-growth/analytics` | When the user wants to set up, improve, or audit analytics tracking and measurement. Also use when the user mentions "set up tracking," "GA4," "Google Analytics... |
| [content-strategy](marketing-growth/content/content-strategy/) | `marketing-growth/content` | When the user wants to plan a content strategy, decide what content to create, or figure out what topics to cover. |
| [copy-editing](marketing-growth/content/copy-editing/) | `marketing-growth/content` | When the user wants to edit, review, or improve existing marketing copy, or refresh outdated content. |
| [copywriting](marketing-growth/content/copywriting/) | `marketing-growth/content` | When the user wants to write, rewrite, or improve marketing copy for any page â€” including homepage, landing pages, pricing pages, feature pages, about pages, ... |
| [product-marketing](marketing-growth/content/product-marketing/) | `marketing-growth/content` | When the user wants to create or update their product marketing context document. Also use when the user mentions 'product context,' 'marketing context,' 'set u... |
| [ab-testing](marketing-growth/conversion/ab-testing/) | `marketing-growth/conversion` | When the user wants to plan, design, or implement an A/B test or experiment, or build a growth experimentation program. |
| [cro](marketing-growth/conversion/cro/) | `marketing-growth/conversion` | When the user wants to optimize, improve, or increase conversions on any marketing page or form â€” including homepage, landing pages, pricing pages, feature pa... |
| [paywalls](marketing-growth/conversion/paywalls/) | `marketing-growth/conversion` | When the user wants to create or optimize in-app paywalls, upgrade screens, upsell modals, or feature gates. |
| [popups](marketing-growth/conversion/popups/) | `marketing-growth/conversion` | When the user wants to create or optimize popups, modals, overlays, slide-ins, or banners for conversion purposes. |
| [pricing](marketing-growth/conversion/pricing/) | `marketing-growth/conversion` | When the user wants help with pricing decisions, packaging, or monetization strategy. Also use when the user mentions 'pricing,' 'pricing tiers,' 'freemium,' 'f... |
| [signup](marketing-growth/conversion/signup/) | `marketing-growth/conversion` | When the user wants to optimize signup, registration, account creation, or trial activation flows. Also use when the user mentions "signup conversions," "regist... |
| [site-architecture](marketing-growth/conversion/site-architecture/) | `marketing-growth/conversion` | When the user wants to plan, map, or restructure their website's page hierarchy, navigation, URL structure, or internal linking. |
| [higgsfield-generate](marketing-growth/creative/higgsfield-generate/) | `marketing-growth/creative` | Generate images/videos via Higgsfield AI. Default: GPT Image 2 for images/design/text, Seedance 2.0 for video, Nano Banana 2/Pro for character/reference image w... |
| [higgsfield-marketplace-cards](marketing-growth/creative/higgsfield-marketplace-cards/) | `marketing-growth/creative` | Generate marketplace product image cards through Higgsfield: compliant main image, secondary product images, and A+ style content modules. |
| [higgsfield-product-photoshoot](marketing-growth/creative/higgsfield-product-photoshoot/) | `marketing-growth/creative` | Generate brand-quality product images through Higgsfield product-photoshoot prompt enhancement on GPT Image 2 / gpt_image_2. |
| [higgsfield-soul-id](marketing-growth/creative/higgsfield-soul-id/) | `marketing-growth/creative` | Train a Soul Character â€” a personalized model on a person's face that Higgsfield uses for identity-faithful image and video generation. |
| [image](marketing-growth/creative/image/) | `marketing-growth/creative` | When the user wants to create, generate, edit, or optimize images for marketing â€” blog heroes, social graphics, product mockups, profile banners, listing visu... |
| [video](marketing-growth/creative/video/) | `marketing-growth/creative` | When the user wants to create, generate, or produce video content using AI tools or programmatic frameworks. |
| [launch](marketing-growth/distribution/launch/) | `marketing-growth/distribution` | When the user wants to plan a product launch, feature announcement, or release strategy. Also use when the user mentions 'launch,' 'Product Hunt,' 'feature rele... |
| [social](marketing-growth/distribution/social/) | `marketing-growth/distribution` | When the user wants help creating, scheduling, or optimizing social media content for LinkedIn, Twitter/X, Instagram, TikTok, Facebook, or other platforms. |
| [free-tools](marketing-growth/lead-gen/free-tools/) | `marketing-growth/lead-gen` | When the user wants to plan, evaluate, or build a free tool for marketing purposes â€” lead generation, SEO value, or brand awareness. |
| [lead-magnets](marketing-growth/lead-gen/lead-magnets/) | `marketing-growth/lead-gen` | When the user wants to create, plan, or optimize a lead magnet for email capture or lead generation. |
| [cold-email](marketing-growth/outreach/cold-email/) | `marketing-growth/outreach` | Write B2B cold emails and follow-up sequences that get replies. Use when the user wants to write cold outreach emails, prospecting emails, cold email campaigns,... |
| [emails](marketing-growth/outreach/emails/) | `marketing-growth/outreach` | When the user wants to create or optimize an email sequence, drip campaign, automated email flow, or lifecycle email program. |
| [prospecting](marketing-growth/outreach/prospecting/) | `marketing-growth/outreach` | When the user wants to find, qualify, and build a list of prospects to reach out to â€” across B2B SaaS, general B2B, or local small businesses. |
| [sms](marketing-growth/outreach/sms/) | `marketing-growth/outreach` | When the user wants to plan, build, or optimize SMS or MMS marketing â€” including welcome flows, abandoned cart texts, post-purchase, win-back, promotional sen... |
| [competitor-profiling](marketing-growth/research/competitor-profiling/) | `marketing-growth/research` | When the user wants to research, profile, or analyze competitors from their URLs. Also use when the user mentions 'competitor profile,' 'competitor research,' '... |
| [competitors](marketing-growth/research/competitors/) | `marketing-growth/research` | When the user wants to create competitor comparison or alternative pages for SEO and sales enablement. |
| [customer-research](marketing-growth/research/customer-research/) | `marketing-growth/research` | When the user wants to conduct, analyze, or synthesize customer research. Use when the user mentions "customer research," "ICP research," "talk to customers," "... |
| [marketing-ideas](marketing-growth/research/marketing-ideas/) | `marketing-growth/research` | When the user needs marketing ideas, inspiration, or strategies for their SaaS or software product. Also use when the user asks for 'marketing ideas,' 'growth i... |
| [marketing-plan](marketing-growth/research/marketing-plan/) | `marketing-growth/research` | When the user needs a comprehensive marketing plan for a client, a company they advise, or their own product. |
| [marketing-psychology](marketing-growth/research/marketing-psychology/) | `marketing-growth/research` | When the user wants to apply psychological principles, mental models, or behavioral science to marketing. |
| [churn-prevention](marketing-growth/retention/churn-prevention/) | `marketing-growth/retention` | When the user wants to reduce churn, build cancellation flows, set up save offers, recover failed payments, or implement retention strategies. |
| [community-marketing](marketing-growth/retention/community-marketing/) | `marketing-growth/retention` | Build and leverage online communities to drive product growth and brand loyalty. Use when the user wants to create a community strategy, grow a Discord or Slack... |
| [onboarding](marketing-growth/retention/onboarding/) | `marketing-growth/retention` | When the user wants to optimize post-signup onboarding, user activation, first-run experience, or time-to-value. |
| [referrals](marketing-growth/retention/referrals/) | `marketing-growth/retention` | When the user wants to create, optimize, or analyze a referral program, affiliate program, or word-of-mouth strategy. |
| [revops](marketing-growth/sales/revops/) | `marketing-growth/sales` | When the user wants help with revenue operations, lead lifecycle management, or marketing-to-sales handoff processes. |
| [sales-enablement](marketing-growth/sales/sales-enablement/) | `marketing-growth/sales` | When the user wants to create sales collateral, pitch decks, one-pagers, objection handling docs, or demo scripts. |
| [elevenlabs](video-production/audio/elevenlabs/) | `video-production/audio` | Generate AI voiceovers, sound effects, and music using ElevenLabs APIs. Use when creating audio content for videos, podcasts, or games. |
| [frontend-design](video-production/design/frontend-design/) | `video-production/design` | Create distinctive, production-grade frontend interfaces with high design quality. Use this skill when the user asks to build web components, pages, or applicat... |
| [openclaw-video-toolkit](video-production/design/openclaw-video-toolkit/) | `video-production/design` | Create professional videos autonomously using claude-code-video-toolkit â€” AI voiceovers, image generation, music, talking heads, and Remotion rendering. |
| [ffmpeg](video-production/editing/ffmpeg/) | `video-production/editing` | Video and audio processing with FFmpeg. Use for format conversion, resizing, compression, audio extraction, and preparing assets for Remotion. |
| [moviepy](video-production/editing/moviepy/) | `video-production/editing` | Python video composition with moviepy 2.x â€” overlaying deterministic text on AI-generated video (LTX-2, SadTalker), compositing clips, single-file build.py vi... |
| [remotion](video-production/editing/remotion/) | `video-production/editing` | Toolkit-specific Remotion patterns â€” custom transitions, shared components, and project conventions. |
| [remotion-official](video-production/editing/remotion-official/) | `video-production/editing` | Best practices for Remotion - Video creation in React |
| [acestep](video-production/generation/acestep/) | `video-production/generation` | AI music generation with ACE-Step 1.5 â€” background music, vocal tracks, covers, stem extraction, audio repainting, and continuation for video production. |
| [ltx2](video-production/generation/ltx2/) | `video-production/generation` | AI video generation with LTX-2.3 22B â€” text-to-video, image-to-video clips for video production. Use when generating video clips, animating images, creating b... |
| [qwen-edit](video-production/generation/qwen-edit/) | `video-production/generation` | AI image editing prompting patterns for Qwen-Image-Edit. Use when editing photos while preserving identity, reframing cropped images, changing clothing or acces... |
| [playwright-recording](video-production/infrastructure/playwright-recording/) | `video-production/infrastructure` | Record browser interactions as video using Playwright. Use for capturing demo videos, app walkthroughs, and UI flows for Remotion videos. |
| [runpod](video-production/infrastructure/runpod/) | `video-production/infrastructure` | Cloud GPU processing via RunPod serverless. Use when setting up RunPod endpoints, deploying Docker images, managing GPU resources, troubleshooting endpoint issu... |

## Provenance

These skills were extracted from the [Auto-Build](https://github.com/) initiative — a 30-day solo-business effort to ship a real revenue-generating digital product (SATED) using Claude Code. Marketing skills are battle-tested against a live product launch; video skills come from the [claude-code-video-toolkit](https://github.com/) used to produce SATED's distribution videos.

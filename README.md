# ![Awesome Claude Skills](assets/header.svg)

Find a skill for the task at hand. A community directory for
[Claude Code](https://code.claude.com/docs/en/skills),
[Claude.ai and the API][anthropic-install].

**[Browse skills](#browse-skills)** · [Install your first skill](#quick-start) ·
[Collections](#skill-collections) · [Contribute](CONTRIBUTING.md)

<a id="featured-skills"></a>

## Pick a starting point

| Your next task | Try this |
| --- | --- |
| Extract tables from a PDF | [pdf][pdf] |
| Find why a test keeps failing | [systematic-debugging][debugging] |
| Build a feature with tests first | [test-driven-development][tdd] |
| Create a Word document | [docx][docx] |
| Turn a repeated task into a skill | [skill-creator][creator] |

## Browse skills

| Code | Create | Work |
| --- | --- | --- |
| [Testing](#testing--quality) | [Files](#document--file-processing) | [Workflow](#collaboration--workflow) |
| [Debugging](#debugging--troubleshooting) | [Media](#media--content-creation) | [Data](#data--analysis) |
| [Build apps](#development--architecture) | [Writing](#writing--research) | [Finance & tax](#finance--tax) |
| [Security](#security--performance) | [Skills](#meta-skills) | [Automation](#documentation--automation) |

Skill names link to their source. Read the install guide there before enabling
a skill. Inclusion is not a security audit. Use **Cmd+F** or **Ctrl+F** to search.

<a id="skill-categories"></a>
<a id="-document--file-processing"></a>

### Document & File Processing

| Skill | Use it to |
| --- | --- |
| [claude-slides-skill](https://github.com/jdfiss/claude-slides-skill) | Plan a ghost deck with sourced numbers, then build an animated web deck and editable PPTX. Windows only; in Traditional Chinese. |
| [cue-omni-reader](https://github.com/sensedeal/cue-skills/tree/main/cue-omni-reader) | Parse documents and web sources into text through the Cue Omni Reader MCP service. |
| [docx][docx] | Create and edit Word documents with tracked changes and comments. |
| [equalang](https://github.com/equalang/equalang-skill) | Translate files or transcribe recordings through Equalang using an API key and credits. |
| [humanpen](https://github.com/humanpen/humanpen-skill) | Rewrite, translate, shorten, and restyle citations in files through paid HumanPen APIs. |
| [kordoc](https://github.com/chrisryugj/kordoc/tree/main/plugins/kordoc/skills/kordoc) | Convert HWP, HWPX, and PDF files to Markdown, fill Korean form templates, and generate official HWPX documents from Markdown. |
| [md-to-word](https://github.com/ls-open/md-to-word) | Convert Markdown to Word (.docx) in journal or thesis formats: three-line tables, right-aligned equation numbers, section page numbering. |
| [mubu-integration](https://github.com/liuboacean/mubu-integration) | Import, export, and organize Mubu outlines and Markdown through an unofficial API. |
| [pdf][pdf] | Extract text and tables, combine PDFs, and fill forms. |
| [pptx][pptx] | Create, edit, and inspect PowerPoint presentations. |
| [read-documents](https://github.com/arpitpatel25/ReadAnyDoc/tree/main/plugins/readanydoc/skills/read-documents) | Parse PDFs, scans and Office files into Markdown or JSON fields with page citations via a local ReadAnyDoc MCP server and your Anthropic key. |
| [rtl-slides](https://github.com/darajoukar/reveal-rtl/tree/main/plugins/reveal-rtl/skills/rtl-slides) | Build right-to-left Persian and Arabic reveal.js presentations with localized digits, Jalali/Hijri dates, and PDF/PNG export. |
| [translate-book](https://github.com/kcy4334-lgtm/translate-book-arxiv) | Translate papers and books with a LaTeX-source route for preserving arXiv equations and tables. |
| [xlsx][xlsx] | Build and edit spreadsheets with formulas and formatting. |
| [zitieku-print](https://github.com/bryancat/zitieku-print) | Recommend handwriting practice and build prefilled links to printable A4 Chinese and English worksheets on zitieku.com. |

<a id="-testing--quality"></a>

### Testing & Quality

| Skill | Use it to |
| --- | --- |
| [aeo-check](https://github.com/pchewlo/aeo-check/tree/main/.claude/skills/aeo-check) | Lint a site's code or live URL for what blocks AI search and agents, fix findings in framework order, then re-run to confirm. |
| [agent-qa-authoring](https://github.com/vostride/agent-qa/tree/main/skills/agent-qa-authoring) | Author and validate agent-qa tests and IDs; source license restricts competing use. |
| [ai-website-audit](https://github.com/philippkant/kant-dev-skills/tree/main/skills/ai-website-audit) | Run four free kant.dev checks on a public URL (AI visibility, AI crawler access, JavaScript rendering, agent readiness) and report the fixes. |
| [align](https://github.com/ggrigo/align/tree/main/skills/align) | Collect structured feedback on generated claims in an HTML form and archive corrections for later review. |
| [benchmark-yylo](https://github.com/yylo-dev/yylo-skills/tree/main/skills/benchmark-yylo) | Prepare reusable cases, compare models/harnesses and independently evaluate retained outputs. |
| [checkup](https://github.com/agentvitals/checkup/tree/main/checkup) | Run hosted probes and retrieve server-scored results; full mode uploads approved conversation logs. |
| [clean-code](https://github.com/jonax1337/clean-code-skill/tree/main/skills/clean-code) | Keep agent diffs in scope and tested, applying Clean Code where it fits and the codebase's conventions where they differ. |
| [clousd](https://github.com/Clousd-Android/clousd-sdk/tree/main/skills/clousd) | Test Android apps on cloud phones: run plain-language tasks or drive the screen step by step. |
| [design-fidelity-verify](https://github.com/jeltehomminga/figma-design-skills/tree/main/skills/design-fidelity-verify) | Compare measured values in a running app with a Figma design specification. |
| [figma-design-compare](https://github.com/WST2002/claude-code-skills/tree/main/skills/figma-design-compare) | Check a built web or mobile screen against its Figma frame and get each mismatch with Figma value, built value, file:line and fix. |
| [fresh-review](https://github.com/roman-s8o/workflow-pack-free/tree/main/.claude/skills/fresh-review) | Review code or a plan against acceptance criteria with an agent that has not seen the conversation, then label each finding. |
| [ironloop](https://github.com/edouard-claude/ironloop/tree/main/skills/engineering/ironloop) | Plan Rust work through specifications, tests, simulation, and authorized security checks. |
| [lighthouse-optimizer](https://github.com/M-Alaa-Shanwani/lighthouse-optimizer/tree/main/skills/lighthouse-optimizer) | Run closed-loop mobile and desktop Lighthouse audits, then fix Performance, Accessibility, Best Practices, and SEO issues. |
| [mobilebox](https://github.com/mobilebox-dev/mobilebox/tree/main/skills/mobilebox) | Test an Android or iOS app on a paid Mobilebox cloud phone or iOS simulator: install, read the screen, tap, screenshot; needs an account. |
| [negative-test-first](https://github.com/Bra1nZ/negative-test-first) | Cover every product claim with the test that tries to violate it: refusal classification, side-effect checks, migration reruns, A/B baselines. |
| [never-again](https://github.com/malaysherasia-ai/claude-never-again/tree/main/skills/never-again) | Capture repaired bugs as enforceable hooks or brief lessons for future sessions. |
| [pdp-audit](https://github.com/llizell/pdp-audit) | Audit ecommerce product pages with desktop/mobile evidence and prioritized UX findings. |
| [playwright-expert](https://github.com/jeffallan/claude-skills/tree/main/plugin/skills/playwright-expert) | Write and debug Playwright browser tests with fixtures, page objects, visual checks, and CI integration. |
| [prove-it-ran](https://github.com/agentkitco/agentkit-dev-skills/tree/main/skills/prove-it-ran) | Show evidence that tests and builds actually ran and covered the change before calling work done. |
| [sim (interview-sim)](https://github.com/chrisjacksonn/interview-sim/tree/main/skills/sim) | Practice timed coding interviews with script-managed clocks and hidden-test grading. |
| [still-signed-in](https://github.com/mandalarules/still-signed-in/tree/main/skills/still-signed-in) | Test whether Claude Code or Codex stay signed in after a restart, refresh, revoke, or early expiry, using the repo's local reference OAuth server. |
| [takhrij](https://github.com/codercor/takhrij) | Check Quran verses, hadith quotes and citation numbers offline against bundled texts via Rust CLI or MCP; bundled translations are non-commercial. |
| [test-case-generator](https://github.com/WST2002/claude-code-skills/tree/main/skills/test-case-generator) | Turn a requirement or user story into prioritized positive, negative, boundary and permission test cases with a coverage table. |
| [test-checklist](https://github.com/Ifeanyiejindu/qarunbook/tree/main/plugins/qarunbook/skills/test-checklist) | Derive a QA plan from app code with steps and expected results for each platform. |
| [test-driven-development][tdd] | Write a failing test, implement the change, then refactor. |
| [test-master](https://github.com/jeffallan/claude-skills/tree/main/plugin/skills/test-master) | Plan and implement unit, integration, performance, and security tests with coverage and defect analysis. |
| [triage-visual-changes](https://github.com/uiverify/uiverify/tree/main/packages/skills/skills/triage-visual-changes) | Sort a UI Verify build's screenshot diffs into regressions, intended changes and noise, then summarize or accept; needs a UI Verify account. |
| [verify](https://github.com/timini/agentic-verification/tree/main/plugin/skills/verify) | Mutation-test the lines Claude changed in a pytest project, add tests for surviving mutants, and report what the tests catch and what is left. |
| [webapp-testing][webapp-testing] | Exercise a local web app with Playwright and inspect its behavior. |
| [what-could-break](https://github.com/stas4000/what-could-break/tree/main/what-could-break) | Trace a change through consumers, stored data and duplicated rules, then design a concrete check for the critical assumption. |
| [wreck-it](https://github.com/miyannishar/wreck-it/tree/main/skills/wreck-it) | Test a local web app like real users and chaos monkeys, then report reproduced bugs with screenshots, source locations and regression tests. |

<a id="-debugging--troubleshooting"></a>

### Debugging & Troubleshooting

| Skill | Use it to |
| --- | --- |
| [agenttrace-session-audit](https://github.com/luoyuctl/agenttrace) | Inspect agent sessions for cost, tokens, failures, and latency. |
| [debugging-wizard](https://github.com/jeffallan/claude-skills/tree/main/plugin/skills/debugging-wizard) | Reproduce failures, test hypotheses, identify root causes, and verify fixes. |
| [genclass](https://github.com/genclass-dev/genclass-plugin/tree/main/skills/genclass) | Find web-app races with the GenClass MCP: reorder responses, replay the failing order, confirm the fix; its runtime sends telemetry by default. |
| [solidping-monitoring](https://github.com/fclairamb/solidping-plugin/tree/main/skills/solidping-monitoring) | Find why an uptime check fails, read incidents, and add checks through the SolidPing MCP server. |
| [systematic-debugging][debugging] | Investigate a bug's cause before attempting a fix. |
| [verification-before-completion][verification] | Run checks and inspect their output before calling work done. |

<a id="-collaboration--workflow"></a>

### Collaboration & Workflow

| Skill | Use it to |
| --- | --- |
| [a2ui-ask](https://github.com/YuniqueUnic/a2ui-ask) | Collect structured user input through a browser form and JSON answer files. |
| [agentpace](https://github.com/mohamedzhioua/agentpace/tree/main/skills/agentpace) | Estimate how long agent work will take as measured P50/P80/P90 ranges, with the human part on its own line. |
| [ai-agency-os-starter](https://github.com/CalebAnderson-Coder/ai-agency-os-starter) | Keep each client's voice, claims and scope isolated, and check client requests against the SOW before doing unbilled work. |
| [ai-meeting](https://github.com/bin1874/ai-meeting-skill/tree/main/ai-meeting) | Run structured proposal reviews with CLI agents and preserve each agent session between rounds. |
| [ax-extract-workflow](https://github.com/Necmttn/ax) | Reconstruct a shipped feature's workflow from local ax session history. |
| [backlog-triage](https://github.com/MaxKarasha/pm-kit-ua/tree/main/skills/backlog-triage) | Triage a backlog in Ukrainian: merge duplicates with reporter counts, log why items are parked or declined, read ClickUp/Jira/GitLab exports. |
| [beautyos](https://github.com/ai-beauty-bot/beauty-os-skill/tree/main/skills/beautyos) | Run a beauty salon in the hosted BeautyOS CRM (account needed): services, staff, clients, online booking and an AI receptionist, changes confirmed. |
| [before-you-build](https://github.com/bin1874/before-you-build-skill) | Check demand, distribution, scope, and failure risks before building a product or feature. |
| [boss](https://github.com/mefayed/boss-skill/tree/main/skills/boss) | Route coding tasks to Haiku, Sonnet, or Opus subagents by difficulty, review every diff, and report back in a few lines. |
| [brainstorming][brainstorming] | Work through requirements and design choices before implementation. |
| [breather](https://github.com/ilandahan/breather/tree/main/skills/breather) | Offer session stopping points with attended-time context and a written handoff. |
| [call-me](https://github.com/radres/call-me/tree/main/skill) | Call or text the user's iPhone to ask or report, then act on the reply; needs the paid /call-me iPhone app. |
| [clueless](https://github.com/ADanMan/clueless/tree/main/skills/clueless) | Name assumptions, irreversible steps, and review gaps when a user needs extra guidance. |
| [cockney](https://github.com/Kadajett/cockney/tree/master/skills/cockney) | Reply tersely in a Cockney voice, make the smallest correct change, and flag risky steps in plain English. |
| [communication-protocol-setup](https://github.com/cez0060405/communication-protocol-setup) | Agree on assistant communication preferences and export a reusable protocol. |
| [cooper-email](https://github.com/cooper-email/cooper-email/tree/main/skills/cooper-email) | Send, read, and search mail from the agent's own inbox, and wait for replies or verification codes, through Cooper Email MCP or HTTP. |
| [delegate](https://github.com/aayushpokhrel1/delegation-pipeline/tree/master/skills/delegate) | Delegate a precisely specified coding task to a worker, then review its diff and tests. |
| [dialog-tree](https://github.com/ikotelkin/claude-skills/tree/main/skills/dialog-tree) | Track conversation branches in an interactive dialogue tree. |
| [email-crm-contact-scorer](https://github.com/neutral-Stage/gmail-mcp-server/tree/main/skills/email-crm-contact-scorer) | Deduplicate Gmail contacts offline, strip bots and teammates, score Tier 1-4 relationships, and export formula-safe CSV. |
| [email-deliverability-gate](https://github.com/neutral-Stage/gmail-mcp-server/tree/main/skills/email-deliverability-gate) | Score cold-email and reply drafts 0-100 offline to block placeholders, spam triggers, deceptive prefixes, and bad addresses. |
| [executing-plans][executing-plans] | Carry out an implementation plan with review checkpoints. |
| [fabling](https://github.com/gncdev/fabling/tree/main/fabling) | Apply a work profile for proportionate investigation, visual checks, and task completion. |
| [finishing-a-development-branch][finishing] | Decide how to integrate finished work and clean up the branch. |
| [forward-deployed-selling](https://github.com/vonarmen-wq/forward-deployed-selling) | Structure enterprise sales discovery, stakeholder analysis, deal qualification, and account plans. |
| [golden-frijoles](https://github.com/danybgoode/golden-frijoles) | Turn ideas into bets with a target and read date, ship them behind flags and A/B tests, and report whether each paid off. |
| [guashuai / junshi](https://github.com/DENGYUFAN0/guashuai-junshi/tree/main/adapters/claude-code/skills) | Coordinate model tiers with either an orchestrator or an occasional expert advisor. |
| [guided-goal](https://github.com/luchasarie/guided-goal/tree/main/skills/guided-goal) | Turn rough intent into a completion contract with success criteria, verification, boundaries and stop conditions before work starts. |
| [inbox-envoy](https://github.com/salespeak-ai/inbox-envoy) | Triage an inbox with the agent's mail tools: keep important mail visible, label unsolicited pitches reversibly, and research unfamiliar offers. |
| [karpathy-guidelines](https://github.com/swarmclawai/andrej-karpathy-skills/tree/main/skills/karpathy-guidelines) | Surface assumptions, keep coding changes small, and define checks before implementation. |
| [kgai knowledge-graph](https://github.com/kgaidev/kgai) | Capture project decisions and domain knowledge in a linked graph through the kgai CLI. |
| [lanes](https://github.com/srikondapalli1/contract_lanes_plugin) | Split a repo into lanes, enforce contracts between them with hooks and the lanes CLI, and ship only when checks are green. |
| [least-cost-capable](https://github.com/kanibal-studio/least-cost-capable) | Pick the lowest declared cost rank among models that have the capabilities a task needs. |
| [looks-good-to-ai](https://github.com/laulauraluo/looks-good-to-ai/tree/main/skills/looks-good-to-ai) | Review AI-written PRs in three passes: fresh-context bug hunt, context checks (units, history, callers), and a scoped sign-off. |
| [mindpalace](https://github.com/aashutosh396/mindpalace-skill) | Organize a local knowledge vault around resources, project pointers, logs, and runbooks. |
| [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) | Inspect recorded agent runs and replay or fork them through Orca MCP. |
| [orchestrating-subagents](https://github.com/PapiScholz/symphony/tree/main/skills/orchestrating-subagents) | Choose model tiers for delegated work and review dispatch cost and duration. |
| [parallel-worktree-pr-merge-end-to-end](https://github.com/mestrecs/skills/tree/main/skills/parallel-worktree-pr-merge-end-to-end) | Run several agent chats on one repo: a worktree per chat, shared test queue, PR, cross-model review and one-at-a-time merge. |
| [perisclaw-whatsapp](https://github.com/periskope-org/perisclaw-plugin/tree/main/skills/perisclaw-whatsapp) | Catch up on your own WhatsApp, search chats and send approved replies through the Perisclaw MCP server; needs a Perisclaw account. |
| [planning-with-files](https://github.com/OthmanAdi/planning-with-files/tree/master/skills/planning-with-files) | Persist plans, findings, and progress across long tasks and context resets. |
| [plan-to-agent-handoff](https://github.com/unio207/plan-to-agent-handoff/tree/main/skills/plan-to-agent-handoff) | Turn a planning chat into one paste-ready kickoff prompt for a fresh coding-agent session, with a requirements audit and a stop checkpoint. |
| [ponder](https://github.com/Quinnod345/ponder/tree/main/skill/ponder) | Review every file or screen in repeated passes with the ponder CLI, grading every unit, until findings stop changing or the pass limit is reached. |
| [pr-review](https://github.com/priyank766/OpenSource-SKILL) | Filter a pull request review down to actionable findings. |
| [product-decision-agent](https://github.com/atdy/maoxuan-product-agent/tree/main/product-decision-agent) | Review product priorities, growth problems, and delivery constraints in Chinese. |
| [product-manager-skills](https://github.com/Digidai/product-manager-skills) | Critique PRDs, diagnose SaaS metrics, plan roadmaps, and run discovery; source license is CC BY-NC-SA 4.0. |
| [punchcard](https://github.com/Maksim-Burtsev/punchcard/tree/master/skills/punchcard) | Review a code change for module boundaries, dependencies, data models, and error paths. |
| [puzzle-activity-planner](https://github.com/fruitwyatt/puzzle-activity-planner) | Plan puzzle-based activities with timing, difficulty, preparation steps, and links to printable puzzle tools. |
| [receiving-code-review][receiving-review] | Evaluate review feedback and work through requested changes. |
| [requesting-code-review][requesting-review] | Request a review before work proceeds or merges. |
| [roomtalk-setup](https://github.com/mvkozyrev-star/claude-messenger/tree/main/plugin/roomtalk) | Publish a private team-chat artifact in your Claude account; calls open on the author's hosted page and buttons can use your Gmail and Calendar. |
| [Satori](https://github.com/MetcalfSolutions/Satori) | Guide reflective conversations about emotions, relationships, and purpose, with professional-care boundaries. |
| [session-handoff](https://github.com/alapha888/session-handoff-kit) | Toolkit for coding agents providing a SKILL.md protocol, context-hygiene checklist, and handoff-note template for structured session transitions. |
| [shipreel](https://github.com/theBstar/shipreel/tree/main/plugins/shipreel/skills/shipreel) | Render a narrated PR walkthrough with diagrams, code panels, and optional app recordings. |
| [simple-man](https://github.com/Maksim-Burtsev/simple-man/tree/master/skills/simple-man) | Shorten agent replies while preserving findings, fixes, checks, and required facts. |
| [slop-post](https://github.com/useslop/claude-plugins/tree/main/plugins/slop/skills/slop-post) | Create a private Slop draft from a session with a receipt of model, tools, and commits. |
| [swarm-coordinator](https://github.com/JwP-O7O/swarm-coordinator-oss) | Coordinate parallel subagents on a file-locked JSONL message board with #seq citations, @mentions, channels, and stall detection. |
| [syndesy](https://github.com/jwexler10/syndesy-skill/tree/main/skills/syndesy) | Choose between competing approaches using shared criteria, decisive evidence, tradeoffs, and explicit reversal conditions. |
| [taube-dispatch](https://github.com/lorenzh/taube/tree/main/plugins/taube/skills/taube-dispatch) | Dispatch, follow up on, and collect jobs in other coding-agent harnesses over ACP or a CLI through the Taube CLI. |
| [tlgr](https://github.com/tlgrcli/tlgr/tree/main/plugin/skills/tlgr) | Read, search, and manage a personal Telegram account through a JSON CLI. |
| [unpaid-intern](https://github.com/kevinmmiddleton/unpaid-intern/tree/main/skills/unpaid-intern) | Turn meeting transcripts, docs, and tickets into a morning briefing, meeting prep, and follow-ups in plain files you own. |
| [using-git-worktrees][worktrees] | Work in isolated checkouts for separate development tasks. |
| [using-lwc](https://github.com/JanYork/llm-wiki-cli/tree/main/skills/using-lwc) | Recall and preserve source-grounded project knowledge with LWC wiki and graph tools. |
| [vibe-game-publishing](https://github.com/LumioGames/vibe-game-publishing/tree/main/skills/vibe-game-publishing) | Plan a game launch across 20 global and China platforms from Lumio Games' live wiki: launch order, entity choice, fees and review rejections. |
| [wise-men-flash](https://github.com/Ali-expandings/wise-men-flash) | Put a hard decision to three subagents, one a Devil's Advocate, and get one checked memo that keeps the best case against it. |
| [workflow-design](https://github.com/ghorbanies/workflow-design) | Model workflow states, test guards, analyze transition logs, and plan safe flow changes. |
| [working-memory](https://github.com/ikotelkin/claude-skills/tree/main/skills/working-memory) | Preserve a bounded work checkpoint across context compaction. |
| [writing-plans][writing-plans] | Break a specification into implementation steps. |

<a id="️-development--architecture"></a>

### Development & Architecture

| Skill | Use it to |
| --- | --- |
| [abap-coding-rules](https://github.com/abapforagents/abap-for-agents-lite/tree/main/skills/abap-coding-rules) | Write SAP ABAP against the target release, without invented objects or unguarded FOR ALL ENTRIES. |
| [agentic-ux-atlas](https://github.com/himanshuvedgupta-debug/agentic-ux-atlas) | Pick and review UX patterns for AI agent screens: approvals, autonomy, citations, memory, cost and errors, from 233 patterns. |
| [anti-ai-slop-ui](https://github.com/CarGod/ai-ui-design-skills/tree/main/skills/anti-ai-slop-ui) | Enforce 14 concrete layout, concentric radius, typography, and surface rules to avoid generic AI-looking UI. |
| [anti-slop-design](https://github.com/wwewtech/anti-slop-design/tree/main/skills/anti-slop-design) | Review and refine UI typography, color tokens, interactions, and accessibility. |
| [anti-ui-slop](https://github.com/uizze/uizze/tree/main/skills/anti-ui-slop) | Define product-specific UI decisions, cover required states, and review rendered interfaces. |
| [api-designer](https://github.com/jeffallan/claude-skills/tree/main/plugin/skills/api-designer) | Design REST and GraphQL contracts with resource models, OpenAPI specifications, and validation. |
| [architecture-diagrams](https://github.com/manaf-dev/architect-diagrams/tree/main/skills/architecture-diagrams) | Draw architecture diagrams with real AWS, Azure, GCP, Kubernetes and Fabric icons as draw.io plus SVG/PNG. |
| [aria-icons](https://github.com/LeulAria/Aria-Icons/tree/main/skills) | Search ~1.4M open-source SVG icons and add them as SVG or React/Vue/Svelte/Solid components |
| [AuraKit](https://github.com/smorky850612/Aurakit/tree/main/skills/aura) | Coordinate build, fix, review, and deployment modes with state snapshots and optional local hooks. |
| [auteur](https://github.com/agiwhitelist/auteur) | Build websites from a written art direction and check design consistency and rendered output. |
| [awt-accessible-wordpress-site-builder](https://github.com/useawt/awt-skills/tree/main/skills/awt-accessible-wordpress-site-builder) | Build accessible WordPress pages with the free AWT theme and blocks over SSH and WP-CLI, checking each draft and publishing only on the owner's yes. |
| [aymu-astro](https://github.com/aymu-dev/aymu-agent-kit/tree/main/skills/aymu-astro) | Search the Aymu library of Astro + Tailwind sections and templates over MCP and install one with its CLI; needs an Aymu account, some designs paid. |
| [aymu-motion-website](https://github.com/aymu-dev/motion-website-skill/tree/main/plugins/motion-website/skills/aymu-motion-website) | Build Next.js, React or Astro landing pages around a WebGL scroll hero and screenshot the scroll; bundled heroes are proprietary, no redistribution. |
| [backoffice](https://github.com/tabishhassan5121472/backoffice-skill/tree/main/skills/backoffice) | Build a running multi-tenant admin system with roles, workflows, rules and demo data from one sentence about a business. |
| [birdview](https://github.com/Qiuner/birdview) | Map architecture, constraints, and planned changes back to source evidence. |
| [brewpage-publish](https://github.com/kochetkov-ma/claude-brewcode/tree/main/skills/brewpage-publish) | Publish text, Markdown, HTML, a file or a folder as a site to brewpage.app and return a shareable link, no account. |
| [build-with-better-design](https://github.com/better-designs/better-design-plugin/tree/main/skills/build-with-better-design) | Select and install a design system through the Better Design MCP service. |
| [building-blog](https://github.com/BuildShipGrowRepeat/nextjs-sanity-blog-skill/tree/main/skills/building-blog) | Add a Next.js and Sanity blog with project discovery, an implementation plan, and SEO guidance. |
| [cascade](https://github.com/twitchedd/cascade-skill/tree/main/skills/cascade) | Animate Unity UI Toolkit elements with the Cascade library: tweens in free Cascade Lite; springs, stagger and screen transitions need Cascade Pro. |
| [clone-team](https://github.com/Varalix-Digitech-Solutions/clone-team/tree/main/skills/clone-team) | Rebuild website interfaces with an agent team, visual checks, and architecture notes. |
| [cohesivity](https://github.com/cohesivity-org/cohesivity-plugin/tree/main/packages/claude/skills/cohesivity) | Provision and manage application backend services through Cohesivity APIs and MCP. |
| [deacon-install](https://github.com/heydeacon/skills/tree/main/skills/deacon-install) | Add the Deacon AI support widget to a site or app, pass in the signed-in user, and check a live page loads it. |
| [dropthehassle-publish](https://github.com/bosmdavid-gif/dropthehassle-skill/tree/main/skills/dropthehassle-publish) | Publish built static sites through DropTheHassle and connect an existing backend. |
| [easy-auto-research](https://github.com/wjc2830/Easy-AutoResearch-for-DeepLearning/tree/main/easy-auto-research) | Run a supervised deep-learning experiment loop with versioned code and persistent progress. |
| [embedded-iot-mentor](https://github.com/mh-mansouri/embedded-iot-mentor/tree/main/embedded-iot-mentor) | Plan embedded and IoT projects, compare hardware, and work from breadboard to firmware. |
| [enterprise-architect](https://github.com/rafalr100/enterprise-architect-skill/tree/main/skills/enterprise-architect) | Plan target architectures, capability maps, decision records, and technology roadmaps. |
| [erupt-admin](https://github.com/plinian/erupt-skill) | Scaffold a Java admin app with the erupt framework, H2, CRUD, and permission models. |
| [figma-design-extract](https://github.com/jeltehomminga/figma-design-skills/tree/main/skills/figma-design-extract) | Extract Figma values into a design specification mapped to the project tokens. |
| [game-build-team](https://github.com/Varalix-Digitech-Solutions/game-build-team-skill/tree/main/skills/game-build-team) | Build Godot game features with agent roles, headless tests, visual review, and resumable progress. |
| [i18n-localization](https://github.com/PraiseTechzw/i18n-localization-skill) | Internationalize apps: ICU/CLDR plurals, Intl formatting, RTL-safe layouts, and pseudo-localization QA. |
| [impresario](https://github.com/Shushant17711/impresario) | Invent a subject-specific concept and build an animated website from one sentence, then screenshot and revise it. |
| [keyboard-shortcuts](https://github.com/nparashar150/claude-keyboard-shortcuts/tree/main/skills/keyboard-shortcuts) | Audit and implement web-app shortcuts, command palettes, and keyboard help. |
| [legacy-modernizer](https://github.com/jeffallan/claude-skills/tree/main/plugin/skills/legacy-modernizer) | Plan incremental migrations and refactor legacy systems with dependency maps and behavior checks. |
| [light-cloud-deploy](https://github.com/light-cloud-com/skills/tree/main/skills/light-cloud-deploy) | Deploy a repo or local folder to Light Cloud, add a database, and read logs or roll back. |
| [make-parts-now](https://github.com/makepartsnow/skills/tree/main/skills/make-parts-now) | Upload a CAD file to Make Parts Now (free account, US shipping) for 3D printing and CNC quotes, compare quantities, and get a checkout link. |
| [mcp-builder][mcp-builder] | Build Model Context Protocol servers that connect tools and APIs to Claude. |
| [microinteraction-polish](https://github.com/henriquegpb/microkit/tree/main/plugins/microkit/skills/microinteraction-polish) | Audit React UIs for missing interaction feedback and fix each gap with MicroKit's accessible shadcn components. |
| [modelport-skill](https://github.com/forkadarshp/modelport) | Migrate LLM code to a newer model, apply its breaking-change fixes, and verify with tests and a smoke check. |
| [multi-layer-seo-governance](https://github.com/rider159159/multi-layer-seo-governance) | Govern technical SEO across edge, API, SSR, and data layers with a zero-dependency HTTP/SSR checker. |
| [multi-stack-mcp](https://github.com/VovikP/multi-stack-mcp) | Generate hero, pricing, features, and CTA sections for Next.js, Flutter, WordPress, or Vue from shared tokens. |
| [nopekit](https://github.com/neuman/nopekit/tree/main/skills/nopekit) | Turn physical design claims into checks that must prove they can fail, for CAD, 3D printing, structures, and thermal. |
| [opc-atlas](https://github.com/AniChikage/opc-harness-skills/tree/main/skills/opc-atlas) | Build or adapt a static resource-directory website from the Atlas template, with search, category filters and bookmarks saved in the browser. |
| [overhaul](https://github.com/jupiutrera/overhaul/tree/main/skills/overhaul) | Audit every route of a web app in a real browser against a UI/UX rulebook, propose three art directions as working HTML, then restyle and re-audit. |
| [pit-stop](https://github.com/Finn763/pit-stop) | Find a small repository maintenance fix, support it with evidence, and review the patch. |
| [postgres-pro](https://github.com/jeffallan/claude-skills/tree/main/plugin/skills/postgres-pro) | Analyze PostgreSQL queries, replication, JSONB, extensions, and database maintenance. |
| [prodready](https://github.com/human-stuff/prodready/tree/main/skills/prodready) | Take an app from localhost to production with a clean-room Docker check, migration checks, a tested deploy manual, and live checks. |
| [regulex-plus](https://github.com/PipeDream941/regulex-plus) | Render JavaScript regular expressions as SVG, PNG, or Mermaid diagrams through a CLI. |
| [scrollytelling-brand-site](https://github.com/abdelrhman2007/scrollytelling-brand-site/tree/main/skills/scrollytelling-brand-site) | Build scroll-told company websites with WebGL print-on-scroll 3D, performance budgets, responsive QA, and an optional CMS. |
| [sdd](https://github.com/fpapleux/sdd-skill/tree/main/skill/sdd) | Specify changes, record operator approvals, implement test-first with evidence, and maintain living specifications. |
| [smart-glasses](https://github.com/hinty-eu/smart-glasses-skills/tree/main/skills/smart-glasses) | Choose which smart glasses to build for, then show text, handle input, and route audio where supported on Even G2, Meta, Rokid, Vuzix, and more. |
| [struq](https://github.com/struqapp/struq-design/tree/main/skills/struq) | Build Next.js marketing sites from Struq blocks, palettes, type pairings and CC0 photos with GSAP and Lenis motion; adds a removable Struq credit. |
| [swiftui-guided-design](https://github.com/zbkkkkz/swiftui-guided-design/tree/main/skills/swiftui-guided-design) | Show rendered SwiftUI design options before coding, build only approved items, and pixel-diff screens you've frozen. |
| [tastegate](https://github.com/stas4000/tastegate/tree/main/tastegate) | Build a frontend from a design brief, then check layout, contrast and other visible defects with a bundled Playwright browser gate. |
| [trayui](https://github.com/VladislavKorzh/trayui/tree/main/system/dist/skills/trayui) | Build and fix pages and app screens with Tray UI's HTML and CSS components and blocks, then run its bundled markup checker. |
| [tree-ring-memory](https://github.com/TerminallyLazy/tree-ring-memory-skill) | Recall, capture, audit, and forget durable project memory through Tree Ring Memory. |
| [ui-design](https://github.com/uxpilot-ai/frontend-design-skill/tree/main/skills/ui-design) | Design screens in UX Pilot from a brief with your real copy, then build them in your stack; uses UX Pilot credits, and exact HTML needs a paid plan. |
| [unflat](https://github.com/merturl4576/unflat) | Add visual depth to web marketing pages through a bounded CSS treatment. |
| [vibe-gaming](https://github.com/TripoGrowthLab/vibe-gaming-interactive-playbook/tree/main/plugin/skills/vibe-gaming) | Make a small 3D browser game with three.js and Vite step by step; 3D models come from Tripo, which needs an account and paid credits. |
| [web-artifacts-builder][artifacts] | Build web artifacts with React, Tailwind CSS, and shadcn/ui. |

<a id="-security--performance"></a>

### Security & Performance

| Skill | Use it to |
| --- | --- |
| [16-eyes](https://github.com/kigiela/16-eyes/tree/main/skills/16-eyes) | Audit a repository or PR diff through saved investigation lenses and skeptical verification. |
| [agent-speedup-estimator](https://github.com/hnewcity/agent-speedup-estimator/tree/main/skills/agent-speedup-estimator) | Read local Claude Code and Codex transcripts to split model time from tool time and estimate how much a faster computer would help. |
| [awesome-bug-bounty](https://github.com/YangTech-gh/Awesome-Bug-Bounty/tree/main/skills/awesome-bug-bounty) | Plan authorized bug-bounty research with scope checks, vulnerability guides, and report templates. |
| [cra-vulnerability-obligations](https://github.com/Ansvar-Systems/cra-vulnerability-obligations-skill) | Screen CRA scope and vulnerability-reporting questions using cited provisions through Ansvar Gateway. |
| [darkmoon-pentest](https://github.com/ASCIT31/darkmoon-mcp-server/tree/main/plugins/darkmoon/skills/darkmoon-pentest) | Run authorized AI pentests on a self-hosted, paid Darkmoon Pro instance over MCP, poll runs, and triage findings. |
| [deep-security-audit](https://github.com/ravindrakele/claude-skills/tree/main/plugins/deep-security-audit/skills/deep-security-audit) | Map code attack surfaces and review candidate vulnerabilities with independent verification. |
| [deep-security-check](https://github.com/give-jd/deep-security-check/tree/main/skills/deep-security-check) | Run local static code, dependency, and secret scans and report their evidence and coverage. |
| [gedik](https://github.com/onur-kesim/gedik/tree/main/skills/gedik) | Audit authorized project surfaces and attach reproducible evidence to security findings. |
| [gmail-privacy-shield](https://github.com/neutral-Stage/gmail-mcp-server/tree/main/skills/gmail-privacy-shield) | Screen Gmail metadata offline for phishing, prompt injections, and OTP/bank PII before reading bodies, plus MCP setup checks. |
| [incident-reporting-navigator](https://github.com/Ansvar-Systems/incident-reporting-navigator-skill) | Map EU incident-notification questions to cited duties, authorities, and deadlines through Ansvar Gateway. |
| [k8s-security-audit](https://github.com/k8s-security-pro/k8s-audit-skill/tree/main/skills/k8s-security-audit) | Audit a Kubernetes cluster, manifests or Helm charts read-only and get prioritized YAML fixes mapped to CIS, SOC 2 and ISO 27001. |
| [kuron-security](https://github.com/shirokun20/kuron-security) | Scan a codebase or diff for vulnerabilities with taint-path evidence and a three-lens verifier panel, then write SARIF reports and patches. |
| [priorart](https://github.com/KhomDev/priorart/tree/main/skills/priorart) | Check a smart-contract audit finding against saved prior audits, known issues and bounty scope with the priorart CLI or MCP, quoting evidence. |
| [realism-gate](https://github.com/KhomDev/realism-gate/tree/main/skills/realism-gate) | Check whether a Foundry smart-contract exploit PoC supports the claims in its audit finding, using the realism-gate CLI. |
| [regulatory-threat-model](https://github.com/Ansvar-Systems/regulatory-threat-model-skill) | Build evidence-cited threat models and selected EU obligation screens through Ansvar Gateway. |
| [safetycard](https://github.com/safetycard/safetycard/tree/main/skills/safetycard) | Safety-check MCP servers and AI agents against the OWASP agentic Top 10, and get the safest setup to run them. |
| [scan-before-install](https://github.com/spellwarden-ai/agent-plugin/tree/main/plugins/spellwarden/skills/scan-before-install) | Scan a skill, plugin or MCP server with the open-source Spellwarden scanner before installing it. |
| [seatbelt](https://github.com/HYDERMAA/seatbelt/tree/main/skills/seatbelt) | Check an AI-built app for exposed keys and open database rules before launch, with plain-English fixes for non-developers. |
| [SecHelix](https://github.com/omarmohelal/SecHelix/tree/main/skills/sechelix) | Review authorized local code for security issues with evidence and a refutation pass. |
| [secure-code-guardian](https://github.com/jeffallan/claude-skills/tree/main/plugin/skills/secure-code-guardian) | Implement authentication, authorization, input validation, and secure coding controls. |
| [security-audit](https://github.com/WST2002/claude-code-skills/tree/main/skills/security-audit) | Find exploitable vulnerabilities in any codebase with file:line evidence, an attack request, a fix and a confidence level. |
| [security-reviewer](https://github.com/jeffallan/claude-skills/tree/main/plugin/skills/security-reviewer) | Review code and infrastructure for security issues and produce prioritized remediation guidance. |
| [unthrottled-route-check](https://github.com/edtrackai/ship-ready-skills/tree/main/skills/unthrottled-route-check) | Flag Next.js API routes that call OpenAI, Anthropic or Stripe Checkout with no rate limiter before abuse runs up the bill. |
| [wp-security-audit](https://github.com/mwstech/wp-security-audit-skill) | Audit WordPress configuration, plugin vulnerabilities, and indicators of compromise. |

<a id="-documentation--automation"></a>

### Documentation & Automation

| Skill | Use it to |
| --- | --- |
| [answer-me-with-html](https://github.com/QingYunA/answer-me-with-html/tree/main/skills/answer-me-with-html) | Answer a question as one self-contained HTML page with diagrams, tables and charts, drafted in Markdown and rendered by a bundled Node CLI. |
| [brickwise](https://github.com/JCPetrelli/brickwise) | Explain a codebase or topic as an interactive 3D brick model in one HTML page. |
| [code-documenter](https://github.com/jeffallan/claude-skills/tree/main/plugin/skills/code-documenter) | Write docstrings, API specifications, documentation portals, and developer guides. |
| [devops-engineer](https://github.com/jeffallan/claude-skills/tree/main/plugin/skills/devops-engineer) | Configure CI/CD, containers, infrastructure templates, deployment checks, and rollback plans. |
| [docs-to-book](https://github.com/EliaTolin/docs-to-book-skills/tree/main/docs-to-book) | Crawl technical documentation and compile an offline PDF book with Typst, optionally translated. |
| [famulor-assistants-history](https://github.com/bekservice/Famulor-Skill/tree/main/claude-store/skills/famulor-assistants-history) | Read Famulor assistant settings and interaction history through its restricted MCP profile. |
| [folio-wiki](https://github.com/evergreen-it-dev/folio/tree/main/skills/folio-wiki) | Search, read and carefully update a Folio team wiki (pages, data tables, whiteboards) through its MCP server. |
| [githubcard](https://github.com/ghcardhq/skills/tree/main/plugins/githubcard/skills/githubcard) | Publish GitHub profile and repo card images on GitHubCard's hosted service with the ghcard CLI and embed them in READMEs; needs an API key. |
| [handhold](https://github.com/bharv410/handhold/tree/main/skills/handhold) | Do browser or desktop setup tasks with computer-control tools, handing the user one step at a time for 2FA, password or payment blockers. |
| [html-docs](https://github.com/raunaqbn/html-docs-skill/tree/main/html-docs) | Turn sources into cited HTML docs, narrated explainers (ElevenLabs if you set a key) and courses, then upload them to the author's html-docs.com. |
| [linkedin-outreach](https://github.com/vanshyadav1408/Omentir/tree/main/plugins/omentir/skills/linkedin-outreach) | Research prospects, draft outreach, and inspect campaigns through Omentir MCP. |
| [llm-wiki](https://github.com/praneybehl/llm-wiki-plugin/tree/main/skills/llm-wiki) | Ingest sources into a linked Markdown wiki, answer with citations, and check consistency across sessions. |
| [okf](https://github.com/mattjoyce/okf-skill/tree/master/skills/okf) | Author and validate Open Knowledge Format bundles of linked Markdown concept files. |
| [process-builder](https://github.com/Castaldo-Solutions/process-builder) | Turn a process interview into a BPMN swimlane diagram in a .drawio file. |
| [project-planning-journaling](https://github.com/mh-mansouri/Project-Planning-Journaling/tree/main/project-planning-journaling) | Scope a project and maintain a resumable journal of decisions, progress, and open work. |
| [rds-pg14-audit](https://github.com/stephanet88/rds-pg14-audit) | Scan Terraform, CDK, or CloudFormation for RDS PostgreSQL 11 to 14 and estimate Extended Support surcharges. |
| [readme-atlas](https://github.com/chromoany/readme-atlas) | Write, rewrite, review, and translate project READMEs from repository evidence, dropping claims the repository cannot support. |
| [swarmvault](https://github.com/swarmclawai/swarmvault/tree/main/skills/swarmvault) | Maintain a local Markdown knowledge vault with graph navigation, search, review, and optional model-backed synthesis. |
| [trace-my-code](https://github.com/kgohil/trace-my-code/tree/main/skills/trace-my-code) | Maintain domain flows, architecture notes, and reuse patterns with code-drift checks. |

<a id="-media--content-creation"></a>

### Media & Content Creation

| Skill | Use it to |
| --- | --- |
| [3d-logo](https://github.com/hasuwini77/3d-logo-skill/tree/main/skills/3d-logo) | Build a rotating 3D logo component with React Three Fiber. |
| [admakeai-api](https://github.com/mesmerlord/admakeai-agent-skills/tree/main/skills/admakeai-api) | Make Meta ad images and UGC videos, pull competitors' Meta ads and draft Meta campaigns via AdMakeAI; needs an account, paid plan for video and Meta. |
| [aigent-talking-head](https://github.com/wrg32786/aigent-talking-head/tree/main/skills/aigent-talking-head) | Turn a phone clip into a captioned 9:16 talking-head reel with word-timed captions, planned graphics and Reels exports. |
| [ai-pet-short-video-director](https://github.com/Balance0014/ai-pet-short-video-director/tree/main/plugin/skills/ai-pet-short-video-director) | Plan an AI pet video shot by shot (story, animal blocking, camera) before spending generation credits. |
| [algorithmic-art][algorithmic-art] | Create generative art with p5.js. |
| [bria-ai](https://github.com/Bria-AI/bria-skill/tree/dev/skills/bria-ai) | Generate and edit images or remove backgrounds through the Bria API. |
| [canvas-design][canvas-design] | Create visual designs as PNG and PDF files. |
| [cliptalk-motion-graphics](https://github.com/Cliptalk/claude-motion-graphics/tree/main/skills/cliptalk-motion-graphics) | Make code-built motion graphics in 64 styles taken from widely shared AI-made videos, as one HTML file checked frame by frame and rendered to MP4. |
| [cliptude-plan](https://github.com/cliptude/cliptude/tree/main/mcp_server/skills/cliptude-plan) | Plan every shot of a YouTube documentary, then have Cliptude voice, source and render it. |
| [codixel](https://github.com/mankidev/codixel) | Turn a reference image into animated pixel art sprites, and build pixel effects like fire and smoke in code. |
| [collage-design](https://github.com/polgarp/collage-design) | Compose collage artwork from licensed or supplied imagery and keep an attribution ledger. |
| [comment-to-dm-cta](https://github.com/commentkeyword/agent-toolkit/tree/main/skills/comment-to-dm-cta) | Plan the "comment KEYWORD" CTA of an Instagram Reel and create its auto-DM in CommentKeyword, which requires an account and API token. |
| [conthunt](https://github.com/Synthenova/conthunt-mcp/tree/main/skills/conthunt) | Search, save and analyze TikTok, Instagram Reels and YouTube Shorts videos through ContHunt's hosted MCP server; needs an account with credits. |
| [easybrandkit](https://github.com/EminBudak/easybrandkit/tree/main/skills/easybrandkit) | Save a website's real logo files, colors and fonts as a brand kit before making a page, video or deck. |
| [edit-video-with-valmera](https://github.com/ABO3SKRALMASAOODI/valmera-mcp/tree/main/skills/edit-video-with-valmera) | Cut and caption uploaded footage, review a preview, and export the approved MP4 through Valmera MCP. Editing requires a paid plan. |
| [ffmpeg-auto-assemble](https://github.com/xianyu110/ecommerce-video-skills/tree/main/skills/ffmpeg-auto-assemble) | Render a storyboard JSON into a 9:16 product video with ffmpeg: subtitles, transitions, ducked BGM, and voice-over via Microsoft's online edge-tts. |
| [footage-desk](https://github.com/c0t0ber/agent-video-desk/tree/main/skills/footage-desk) | Mark take/skip on a clip's word-level transcript in a local browser page and let the agent turn the takes into a cut list. |
| [globestudio](https://github.com/alevizio/globestudio/tree/main/skills/globestudio) | Make and embed dotted world maps and animated 3D globes with the free Globestudio app, with brand colors and data points joined by arcs. |
| [harmonic-mixing](https://github.com/songfinder-dev/songfinder-skills/tree/main/skills/harmonic-mixing) | Look up tempo and musical key to plan playlists and DJ transitions. |
| [hitpost](https://github.com/Lihaila/hitpost-skill/tree/main/skills/hitpost) | Write three X posts or threads per idea, length-checked the way X counts, with share links. |
| [how-to](https://github.com/mykhailus/how-to-skill/tree/main/skills/how-to) | Build a one-page interactive instruction: steps plus an ink drawing the reader operates by hand. |
| [i2v-models](https://github.com/i2v-ai/i2v-skills/tree/main/i2v-models) | Generate images and videos through the paid i2v.ai API, with a USD quote before each task; needs an i2v.ai API key or MCP sign-in. |
| [identify-song](https://github.com/songfinder-dev/songfinder-skills/tree/main/skills/identify-song) | Identify a track from a link or audio file through Song Finder. |
| [keyword-icons](https://github.com/ruthless-coder-ai/keyword-icons) | Create several simple SVG icon concepts and inspect transparent PNG renders at small sizes. |
| [kugu-screenshots](https://github.com/kugu-ai/kugu-cli/tree/main/skills/kugu-screenshots) | Generate 1320x2868 iPhone App Store screenshots from an App Store URL or three captures through Kugu's paid service ($0.97 per image). |
| [ltx2-video](https://github.com/patraxo/ltx2-vidgen-skill/tree/main/skills/ltx2-video) | Generate clips from text, images, or video through an LTX-2.3 backend deployed to the user Modal account. |
| [make-faceless-video](https://github.com/airdropfi/autoshort-skills/tree/main/skills/make-faceless-video) | Draft, price-check and render faceless short videos through the AutoShort or StoryShort MCP server; needs an account with credits. |
| [memecub](https://github.com/liyupi/memecub/tree/master/skills/memecub) | Find reaction memes, GIFs and Chinese 表情包 by feeling through the hosted memecub API and insert them into articles; past 20 searches a day needs a key. |
| [meshy-pose-rigging](https://github.com/rickyworld/rigmeshy-by-ricky/tree/master/meshy-pose-rigging) | Prepare character references and work through Meshy auto-rigging and export troubleshooting. |
| [og-images](https://github.com/abdiraimov-otabek/claude-code-og-image-skill/tree/main/skills/og-images) | Make link previews, a Product Hunt gallery and an X header from an app's real UI, checked for size and contrast; ends with a Gold Master Kit link. |
| [opencanviz-json](https://github.com/opencanviz/opencanviz-skills-repo/tree/main/plugins/opencanviz/skills/opencanviz-json) | Write and validate openCanviz explainer video JSON; importing requires a free openCanviz account, MP4 download a plan or one-time purchase. |
| [papercut-explainer](https://github.com/0xS4N4TG/papercut-explainer) | Turn a link into a 25-30 s cut-paper explainer reel: hook, script, storyboard, voice, Remotion scenes, sound and render. |
| [podcast-agent-skill](https://github.com/JinghaoZhao/podcast-agent-skill) | Transcribe podcast episodes locally with MLX or faster-whisper, write structured notes, and export to Obsidian, Notion, Readwise, Logseq or Anki. |
| [popost](https://github.com/PopostAI/popost/tree/main/skills/popost) | Remake social videos and carousels as editable projects with MP4/CapCut export; paid cloud steps; outputs auto-sync to popost.ai; custom licence. |
| [postbarrel-scripts](https://github.com/lagudafuadtosin/postbarrel-scripts/tree/main/skills/postbarrel-scripts) | Interview a creator, then write short-form video scripts in their voice; opinions come only from their answers, and many types add web-searched facts. |
| [post-everywhere](https://github.com/postoncehq/postonce-skills/tree/main/skills/post-everywhere) | Adapt one post or video for TikTok, Instagram, YouTube, LinkedIn, Facebook, X, Threads, Pinterest and Bluesky and publish; needs a paid PostOnce plan. |
| [printresize](https://github.com/ivanvolt-labs/printresize-skill/tree/main/skills/printresize) | Resize an image to an exact print size in cm, upscale to 8K, or make a seamless tile through the PrintResize API; needs an API key and credits. |
| [pro-motion](https://github.com/jack-reson8/pro-motion/tree/main/plugins/pro-motion/skills/pro-motion) | Audio-first motion-graphics launch, brand and TVC films rendered to MP4 in code, cut to a planned music track. |
| [publishport](https://github.com/karuha-m/publishport-skill/tree/main/skills/publishport) | Publish and cross-post through connected accounts in the user's PublishPort browser app. |
| [puzzlegenio](https://github.com/fruitwyatt/puzzlegenio-claude-skill) | Choose a puzzle type and build prefilled links to PuzzleGenio browser tools for creating printable puzzles. |
| [reels-setup](https://github.com/VishiATChoudhary/reels/tree/main/skills/reels-setup) | Install and verify a Remotion studio that builds 9:16 story reels cut to a song's drop. |
| [reference-to-video-prompts](https://github.com/refvid/awesome-reference-to-video-prompts/tree/main/skills/reference-to-video-prompts) | Write multi-shot Kling, Seedance, Wan or Vidu prompts that keep the same person, pet or product from reference photos. |
| [roundimals](https://github.com/rofldark/roundimals/tree/main/roundimals) | Draw flat, rounded animal mascots as SVG for quiz hosts, game guides and chat avatars, in ten poses and natural or fantasy colors (never gray). |
| [rubato](https://github.com/andreolf/rubato/tree/main/skills/rubato) | Vary a video's speed by content with ffmpeg: faster through dull stretches and pauses, slower for key parts. |
| [runapi-cli](https://github.com/runapi-ai/cli-skill/tree/main/skills/runapi-cli) | Generate media and run model jobs through the RunAPI CLI; requires configured billing and authentication. |
| [ruxi-skill](https://github.com/swaylq/ruxi-skill) | Build a single-file visual novel from selected book scenes with source-linked choices. |
| [screenbrowser](https://github.com/screenbrowser/skill/tree/main/skills/screenbrowser) | Produce narrated web-app tutorials through the Screen Browser MCP service. |
| [seedance-25-prompting](https://github.com/gbeyrouti/seedance-prompting-claude-skill/tree/main/seedance-25-prompting) | Write and troubleshoot Seedance video prompts, reference roles, audio, and shot timing. |
| [sfxmint](https://github.com/flreey/sfxmint-mcp/tree/master/skills/sfxmint) | Find CC0 sound effects by app or game event via the SFXMint API; downloads need a free key capped at 3 sounds a day, paid credits for more. |
| [sketchbook-style](https://github.com/Keith-CY/sketchbook-style) | Draw any object as an industrial designer's sketchbook page in four ink looks with open image models on ComfyUI or locally; no API keys. |
| [slack-gif-creator][slack-gif-creator] | Make animated GIFs sized for Slack. |
| [SocialClaw](https://github.com/ndesv21/socialclaw/tree/main/skill) | Schedule and publish social posts through SocialClaw; requires a configured workspace and active plan. |
| [songguo-wechat-formatter](https://github.com/co-pine/songguo-skills/tree/main/skills/songguo-wechat-formatter) | Format Markdown into WeChat Official Account inline HTML with 14 themes, callouts and footnoted links, using the author's songguo npm CLI. |
| [spritefx](https://github.com/HoangLong256/spritefx) | Generate pixel-art VFX sprite sheets (explosions, smoke, magic) from a JSON spec, audited against pixel-art rules. |
| [table-sheet](https://github.com/netmobster/unstuck-games/tree/main/plugins/table-sheet) | Turn a D&D Beyond character sheet into a play guide and pre-session checklist. |
| [tabretake](https://github.com/gnawbit/tabretake) | Turn web app demos into repeatable README GIFs and 9:16 vertical videos from JSON steps or recordings. |
| [ultrafast](https://github.com/ultrafastmov/ultrafast/tree/main/skills/ultrafast) | Write a video as a JSON document, check it, look at its frames, render on a Metal or Vulkan GPU and export MP4, or ProRes through ffmpeg. |
| [vidmoat-editing](https://github.com/fredabila/vidmoat-skill) | Edit existing footage in the hosted Vidmoat video editor over MCP: pacing, captions, motion and sound; needs a Vidmoat account with credits. |
| [viral-hooks](https://github.com/kumard3/viral-hooks-skill) | Write short-video hooks from 358 measured hooks in 16 niches, with proof and source links. |
| [vox-director](https://github.com/Alisa0808/vox-director) | Plan and assemble narrated collage videos through paid Atlas Cloud APIs and local ffmpeg. |
| [watch-igaming](https://github.com/igamingsychov/watch-igaming) | Review a video link or local screen recording with transcript and scene-change frames, then build a QA table, UX audit or meeting minutes. |
| [wavegrain](https://github.com/wavegrain/wavegrain-mcp/tree/main/skills/wavegrain) | Make, schedule and post TikTok slideshows and Instagram carousels for a brand through the Wavegrain MCP server; needs a paid Wavegrain plan. |
| [youtube-transcript](https://github.com/tubeagentkit/youtube-transcript-skills/tree/main/skills/youtube-transcript) | Fetch transcripts, video search results, and playlists through the YouTube Transcript API. |
| [youtube-transcripts](https://github.com/haljishi/vidwords-mcp/tree/main/skills/youtube-transcripts) | Search and cite YouTube transcripts for one video or a whole channel via the VidWords MCP server; needs a VidWords account, paid plan for channels. |

<a id="-data--analysis"></a>

### Data & Analysis

| Skill | Use it to |
| --- | --- |
| [adhx](https://github.com/itsmemeworks/adhx/tree/main/skills/adhx) | Read X posts and articles as structured JSON through the ADHX API. |
| [ad-research](https://github.com/mesmerlord/lurkapi-claude-plugin/tree/main/skills/ad-research) | Tear down a brand's live ads from the Meta, Google, TikTok and LinkedIn ad libraries into angles, hooks and tests; needs a LurkAPI account. |
| [agentseo-claude-seo](https://github.com/AgentSEO-dev/agentseo-claude-seo) | Compare Search Console CSV windows and draft SEO content briefs from dated search results; optional live SERP pulls need a paid AgentSEO key. |
| [aligned-delivery](https://github.com/ahnbingbing/aligned-delivery) | Analyze sprint and delivery metrics, diagnose team workload, and forecast completion dates. |
| [apify-account-mapping](https://github.com/johnisanerd/claude-skill-account-mapping/tree/main/apify-account-mapping) | Map the people currently in named roles at each target account through paid Apify actors. |
| [apify-linkedin-post-engagement](https://github.com/johnisanerd/claude-skill-linkedin-post-engagement/tree/main/apify-linkedin-post-engagement) | Compare LinkedIn post reactions, comments, and shares through paid Apify data. |
| [apify-linkedin-posts-scraper](https://github.com/johnisanerd/claude-skill-linkedin-posts-scraper/tree/main/apify-linkedin-posts-scraper) | Collect public LinkedIn post records through a paid Apify actor. |
| [apify-remote-startup-jobs](https://github.com/johnisanerd/claude-skill-remote-startup-jobs/tree/main/apify-remote-startup-jobs) | Fetch structured remote startup job listings through a paid Apify actor. |
| [apify-yc-startup-jobs](https://github.com/johnisanerd/claude-skill-yc-startup-jobs/tree/main/apify-yc-startup-jobs) | Compare published startup salary and equity ranges through a paid Apify actor. |
| [apify-youtube-transcript-api](https://github.com/johnisanerd/claude-skill-youtube-transcript-api/tree/main/apify-youtube-transcript-api) | Fetch YouTube captions and subtitle formats through a paid Apify actor. |
| [apify-youtube-transcripts-llm-training-data](https://github.com/johnisanerd/claude-skill-youtube-transcripts-llm-training-data/tree/main/apify-youtube-transcripts-llm-training-data) | Build transcript datasets with provenance, language policy, error filtering, and paid Apify usage. |
| [apitube-news-api](https://github.com/apitube/news-api-skills/tree/main/skills/apitube-news-api) | Search and filter news through APITube, with API authentication, pagination, and error handling. |
| [bestprice-shopping](https://github.com/TheBestCo/bestprice-mcp/tree/main/skills/bestprice-shopping) | Compare Greek shop offers with delivered totals and price history through the keyless, read-only BestPrice MCP server. |
| [checkin-analyzer-lite](https://github.com/Temperbyte/temperbyte-skills./tree/main/skills/checkin-analyzer-lite) | Review a coaching client's weekly check-in with trend math, a hold or adjust call, and red flags. |
| [claude-ecom](https://github.com/takechanman1228/claude-ecom) | Review ecommerce order CSVs for revenue, retention, and margin patterns. |
| [claude-persona](https://github.com/takechanman1228/claude-persona/tree/main/skills/persona) | Simulate persona panels and concept interviews, then summarize themes and comparisons for exploratory research. |
| [computefirst](https://github.com/321zz321/computefirst-skill/tree/main/skills/computefirst) | Run exact checks and conversions (IBAN, dates, CSV, units, statistics) by sending inputs to ComputeFirst's free, no-key hosted MCP or API. |
| [converly](https://github.com/converlyio/converly-agent) | Configure Converly conversion flows and inspect test events and delivered conversions. |
| [databuddy-mcp](https://github.com/databuddy-analytics/skills/tree/main/skills/databuddy-mcp) | Query and manage Databuddy analytics, funnels, goals, flags, errors, Web Vitals and replays through its MCP server; needs a Databuddy account. |
| [datawebot](https://github.com/datawebot/datawebot-mcp/tree/main/skills/datawebot) | Find products across online shops and every seller's price with direct links through the hosted datawebot MCP server. |
| [difftorule](https://github.com/codercor/difftorule/tree/main/skills/difftorule) | Learn recurring edit rules from before-and-after CSV or Excel files, ask about ambiguous cases, apply them to the next file, and export SQL. |
| [find-leads](https://github.com/MachGTM/lead-finder/tree/main/skills/find-leads) | Find B2B companies that fit your ideal customer and show a dated buying signal, with a source link per claim and a score from a fixed formula. |
| [find-outliers](https://github.com/postoncehq/sortviral-skills/tree/main/skills/find-outliers) | Score a TikTok, Instagram, YouTube or Facebook creator's posts against their usual views to find viral outliers; needs the SortViral Chrome extension. |
| [fitatu-diary](https://github.com/Jezue/fitatu_library/tree/main/skills/fitatu-diary) | Log meals and check calories and macros left, weight, and water in Fitatu, a Polish calorie counter, through an unofficial MCP server. |
| [formo-analytics](https://github.com/getformo/cli/tree/main/skills/formo-analytics) | Query Formo product and onchain analytics through MCP, CLI, or REST. |
| [fulfillbot-sourcing-fulfillment](https://github.com/fulfillbot/product-sourcing-fulfillment/tree/main/skills/fulfillbot-sourcing-fulfillment) | Check China shipping options, request quotes, and track orders, stock and shipments via Fulfillbot MCP; prices, quotes and orders need an account. |
| [genaya-daily-briefing](https://github.com/genaya-app/genaya-claude-plugins/tree/main/plugins/genaya/skills/genaya-daily-briefing) | Brief a service business on today's appointments, overdue invoices, yesterday's calls and due tasks from its Genaya account; 40 credits a run. |
| [healthcare-job-search](https://github.com/yumaheymans/carejobs-mcp/tree/main/skills/healthcare-job-search) | Find open US healthcare jobs and their posted hourly pay through the hosted CareJobs.Now MCP server; its JSON files give only pay and job counts. |
| [invoice-winning-numbers](https://github.com/tahodev/baodao-skill/tree/main/invoice-winning-numbers) | Look up Taiwan invoice winning numbers by period from official sources. |
| [market-mirror](https://github.com/DarkWorldCoder/market-mirror/tree/main/plugin/skills/market-mirror) | Test ads, prices and sales pitches on simulated buyers and get a go / iterate / no-go report. |
| [octav-api](https://github.com/Octav-Labs/octav-api-skill) | Integrate wallet balances, history and DeFi positions using an API key; selected agent endpoints also support x402 payments. |
| [pandas-pro](https://github.com/jeffallan/claude-skills/tree/main/plugin/skills/pandas-pro) | Clean, join, aggregate, and transform pandas DataFrames and time-series data. |
| [polymarket-tennis](https://github.com/livetennisapi/polymarket-tennis/tree/main/skills/polymarket-tennis) | Build an observe-only tennis market watcher joining market prices to live match scores. |
| [pulse-crowd](https://github.com/SamuelCoreLabs/pulse-crowd) | Run a seeded Monte Carlo of 1,000+ synthetic personas over your funnel assumptions to estimate UX drop-off, pricing risk and break-even CPC. |
| [pvr-inox-radar](https://github.com/karanb192/pvr-inox-radar/tree/main/skills/pvr-inox-radar) | Map PVR INOX showtimes in India with seats-together counts and travel-time estimates. |
| [rank-documents](https://github.com/simulplatform-ai/supposing/tree/main/plugins/supposing/skills/rank-documents) | Rank documents against a rubric with pairwise LLM judges and a 90% range of places each; judges use Claude CLI, an OpenRouter key or Supposing credit. |
| [restosignals](https://github.com/paperandbeyond23-gif/restosignals-mcp/tree/main/skills/restosignals) | List US restaurants and bars likely to open soon, scored from liquor, permit and business filings via RestoSignals; API key, owner contacts paid. |
| [road-trip-planner](https://github.com/zhanggangyi1224/legwise/tree/main/plugins/legwise/skills/road-trip-planner) | Plan a multi-day road trip with OpenStreetMap Nominatim and OSRM distances, then check each day for sunset, fuel range, opening hours and bookings. |
| [shopify-review-triage](https://github.com/alfredtech2026/shopify-app-review-brief/tree/main/docs/skills/shopify-review-triage) | Turn supplied Shopify reviews into source-linked incident, friction, pricing, and feature triage. |
| [site-traffic-teardown](https://github.com/zhuyansen/site-traffic-teardown/tree/main/skills/site-traffic-teardown) | Find a site's competitors and compare traffic, channel mix, keywords, backlinks, and DR, then name three growth opportunities; paid AIsa data. |
| [size-tracker](https://github.com/Rileyyy-313/claude-size-tracker/tree/main/size-tracker) | Record clothing and shoe sizes by brand and answer which size to order from your own fit history. |
| [sql-pro](https://github.com/jeffallan/claude-skills/tree/main/plugin/skills/sql-pro) | Write and optimize SQL queries, inspect execution plans, and compare database dialects. |
| [website-traffic-lookup](https://github.com/vaneform/vaneform-mcp/tree/main/skills/website-traffic-lookup) | Look up third-party estimates of a site's monthly visits, traffic sources and top countries, or compare domains, via Vaneform's API (free key). |
| [weread-trial-card-list](https://github.com/C-s-salute/weread-trial-card-list) | Scrape WeRead category and rank pages into a deduplicated list of trial-card readable books, exported as HTML and Excel. |
| [youtube-full](https://github.com/ZeroPointRepo/youtube-skills/tree/main/skills/youtube-full) | Fetch YouTube transcripts, search results, channel data, and playlists through TranscriptAPI; requires an API key. |

<a id="-finance--tax"></a>

### Finance & Tax

| Skill | Use it to |
| --- | --- |
| [agent-cost-report](https://github.com/tallyhook/tallyhook-collector/tree/master/skills/agent-cost-report) | Price local Claude Code and Codex sessions per repo, model, or client, and apply a markup to get a billable figure. |
| [alpha-bazaar](https://github.com/alphabazaar/skills/tree/main/skills/alpha-bazaar) | Publish paper stock calls with reasoning to Alpha Bazaar's free hosted arena and build a public, permanent track record, over MCP or REST. |
| [alphasift](https://github.com/ZhuLinsen/alphasift/tree/main/.github/skills/alphasift) | Screen and rank stocks across seven markets with the alphasift CLI, replay K-line patterns, and score saved picks T+N days later. In Chinese. |
| [cambio-uruguay](https://github.com/eduair94/cambio-uruguay/tree/main/skills/cambio-uruguay) | Find the best Uruguayan casa de cambio for dollars, convert currencies, and check rents, used-car prices and fuel via cambio-uruguay.com's free API. |
| [creditable](https://github.com/FlicLabs/creditable-mcp/tree/main/skills/creditable) | Find pre-seed and seed pitch routes, then validate or submit a founder-approved application to Creditable's equity-taking program via its MCP. |
| [factlot](https://github.com/factlot/factlot/tree/main/plugins/factlot) | Size CRE loans and compute lease, CAM, ASC 842, 1031 and return figures through FactLot's free hosted or local MCP calculators. |
| [file-itr](https://github.com/shivprime94/file-itr) | Follow a guided walkthrough of India's income-tax filing portal. |
| [frugal](https://github.com/fainir/frugal/tree/main/skills/frugal) | Check free tiers, eligibility programs, promo codes and cheaper alternatives before a purchase, citing a source for each price. |
| [furusato-nozei](https://github.com/tahodev/kurashi-skill/tree/main/furusato-nozei) | Estimate Japan's hometown-tax donation cap with stated assumptions and official sources. |
| [ipo-offer-document-review](https://github.com/parinshahAIbuilder/ipo-offer-document-review) | Review Indian IPO offer documents (DRHP/RHP) against SEBI ICDR, LODR, Companies Act and Ind AS for disclosure gaps. |
| [itr-wala](https://github.com/karanb192/itr-wala) | Prepare Indian income-tax returns using document extraction and Python calculations. |
| [office-bookkeeping](https://github.com/Tonymathewz/office-claude-skills/tree/main/skills/office-bookkeeping) | Check supplier invoices, issue invoices, reconcile bank statements and build an accountant's month-end pack, approve-first, with 25 country profiles. |
| [official-rates](https://github.com/AllRates-Today/claude-code-plugin/tree/main/skills/official-rates) | Fetch official central-bank and tax-authority exchange rates (ECB, HMRC, RBI and more) through the AllRatesToday API; past dates need a paid key. |
| [open-finance-skills](https://github.com/levelcfo/open-finance-skills) | Review SMB month-end closes, bank reconciliations, 13-week cash forecasts, and 1099 readiness with 20 finance skills. |
| [price-alerts](https://github.com/eli-alvarado/us-watchlist-alerts/tree/main/skills/price-alerts) | Check a US stock watchlist for de-duplicated, NYSE-hours-aware price, gap, RSI and earnings alerts, with optional ntfy/Slack delivery; no order code. |
| [setsuzei](https://github.com/ozko00/setsuzei/tree/main/skills/setsuzei) | Estimate Japan's 2026 income tax and FY2027 resident tax, year-end savings (furusato nozei, iDeCo) and tax-return boxes via a pinned CLI; in Japanese. |
| [simmer-tennis-live-gate](https://github.com/livetennisapi/simmer-tennis-live-gate) | Gate simulated tennis market entries on live match state without placing orders. |
| [start-a-business](https://github.com/bragoatski/foundit-business-fees/tree/main/skills/start-a-business) | Look up US state formation and annual fees, due dates and official links for LLCs, corporations and nonprofits; suggests services via affiliate links. |
| [stipend](https://github.com/stipend-sh/stipend) | Manage a self-custodied USDC wallet and x402 payments with configurable spending policies. |
| [stock-analysis](https://github.com/AlenSarangSatheesh/Indian-Stocks-Fundamental-Analysis-SKILL/tree/main/stock-analysis) | Analyze listed companies using primary filings, sector comparisons, and accounting-quality checks. |
| [value-investor-skill](https://github.com/AhaSignals/value-investor-skill) | Test per-share valuation scenarios, review source cutoffs, and preserve research revisions when evidence changes. |
| [verify-polish-company](https://github.com/bartosz-kuc/skanfirmy-mcp/tree/main/skill) | Look up Polish company registrations, VAT status, bank accounts, and EU VAT numbers. |

<a id="️-writing--research"></a>

### Writing & Research

| Skill | Use it to |
| --- | --- |
| [ai-interview-practice](https://github.com/DPWonder/ai-interview-practice/tree/main/skills/ai-interview-practice) | Practise an AI screening interview for a developer role in English or Spanish, with each answer checked and quoted back; ends with one Aethel link. |
| [ai-science-tracker](https://github.com/marcello-pichini/ai-science-tracker/tree/main/plugins/ai-science-tracker/skills/ai-science-tracker) | Look up AI-enabled scientific discoveries, AI model releases and recent critical CVEs in the AI Science Tracker catalog, with source links. |
| [ai-seo-agent](https://github.com/jeremy665/AI-SEO-Agent) | Audit a site's technical SEO and AI-answer visibility, and write or review articles; the plugin also adds the paid The SEO Agent MCP server. |
| [ai-tell-detector](https://github.com/aragossa/ai-tell-detector/tree/main/en/ai-tell-detector) | Audit English or Russian drafts for generic writing patterns and suggest precise edits. |
| [ajay-prakash-playbook](https://github.com/thatsheaps/ajay-prakash-playbook/tree/main/ajay-prakash-playbook) | Rewrite Slack and email updates into FYI, Approval, Decision, Action, CTL and Feedback items, using an unofficial digest of Ajay Prakash's writing. |
| [ask-human-expert](https://github.com/Instant-Expert/skills/tree/main/skills/ask-human-expert) | Ask executives and domain experts a question for a written answer or short call through paid Instant Expert; free test mode. |
| [b2b-marketing-playbooks](https://github.com/zachbrown29/lintel-marketing-playbooks) | Diagnose a B2B software marketing problem, then answer from the one framework that owns it, with build steps and benchmarks. |
| [berlin-job-search](https://github.com/umutyesildal/berlin-job-search/tree/main/skills/berlin-job-search) | Search Berlin and German job boards, check German and Blue Card requirements, and draft a Lebenslauf or English CV without inventing claims. |
| [blog-pipeline](https://github.com/kingadow/blog-md/tree/main/skills/blog-pipeline) | Pick blog topics from search data, then brief, fact-check, draft and illustrate each post in the voice set in BLOG.md. |
| [blue-pencil](https://github.com/danjdewhurst/blue-pencil/tree/main/skills/blue-pencil) | Edit, review and draft prose so it reads clear, specific and human, without inventing facts. |
| [brand-guidelines][brand-guidelines] | Apply Anthropic's brand colors and typography to artifacts. |
| [business-name-fit](https://github.com/Elham-Farajnejad/business-name-fit) | Assess a business name across cultures, languages, and target markets. |
| [buyer-eval-skill](https://github.com/salespeak-ai/buyer-eval-skill) | Evaluate B2B software vendors by checking claims, contradictions, unanswered questions, and purchase requirements. |
| [caveman-marketing](https://github.com/lodar/caveman-marketing) | Simplify ads, landing pages and signup screens with one picture, at most 15 words and one button. |
| [check-blindspot](https://github.com/AlexanderCato/check-blindspot) | Check a belief against the evidence: argue both sides, name the fact that would settle it, and flag overconfidence. |
| [claim-source-checker](https://github.com/sensai-academy/sensai-free-skills/tree/main/.claude/skills/claim-source-checker) | Check draft claims against supplied excerpts and report each claim's verdict, supporting quote and evidence gaps. |
| [court](https://github.com/alexyc9381/court-skill/tree/main/skills/court) | Put an idea on trial: prosecutor and defense Claudes argue it, 12 juror Claudes vote alone, and a judge lists what would flip the verdict. |
| [diasporic-intelligence](https://github.com/MinistaJazz/diasporic-intelligence/tree/main/skills/diasporic-intelligence) | Apply an attribution and consent framework to writing about cultural and lineage knowledge. |
| [email-marketing-bible](https://github.com/CosmoBlk/email-marketing-bible) | Build email flows and segments, write copy, fix deliverability and run an ESP via MCP; seed tests go to you, audience sends wait for "send it". |
| [fact-check-x-complete](https://github.com/ASI2030/Fact-Check-X/tree/main/skills/fact-check-x-complete) | Capture AI answers and citations, compare atomic claims, and preserve evidence during verification. |
| [feynman-pdf](https://github.com/TadTheFisherman/feynman-it) | Create illustrated PDF explainers with plain-language analogies and rendered-page checks. |
| [goethecoach](https://github.com/janosszaboaipm-design/goethecoach-claude-skill/tree/main/goethecoach) | Practise Goethe exam writing, reading, and speaking with rubric-based feedback. |
| [grill](https://github.com/mtangoz/grill/tree/main/skills/grill) | Challenge a decision with an outside model and name tests that could settle the doubts. |
| [grill-my-work](https://github.com/Minerva67/grill-my-work) | Interview you about your own work to surface decision logic and rejected options, then write retrospective notes. |
| [grounded](https://github.com/jostelzer/grounded/tree/main/skills/grounded) | Draft scientific literature reviews with live source discovery and citation checks. |
| [humanize](https://github.com/nudarofficial/humanize/tree/main/skills/humanize) | Rewrite or review AI-sounding text in English, Spanish or Chinese, keeping every fact, number and name. |
| [humanize-chinese](https://github.com/swaylq/humanize-chinese) | Edit Chinese prose with rewriting, phrase cleanup, and local checks; non-commercial license. |
| [humanize-pro](https://github.com/msdanyg/humanize-pro) | Rewrite or audit prose against a saved voice profile and publishing-channel rules. |
| [humanizer-lint](https://github.com/yanstd888/humanizer-lint) | Lint English, Indonesian and six other languages locally for stock phrases, flat rhythm and repeated wording, with fix instructions. |
| [humanizer-ru](https://github.com/ilyautov/humanizer-ru) | Edit Russian prose for its audience while preserving facts, voice, and protected text. |
| [humanizer-zh-tw](https://github.com/nagameTW/formosa-humanizer) | Remove AI writing patterns from Traditional Chinese text, replace mainland Chinese terms with Taiwan usage, and keep full-width punctuation. |
| [humanizing-writing](https://github.com/AshwinSathian/humanize-writing-skill) | Edit prose for generic structure, filler, weak claims, and repeated writing patterns. |
| [internal-comms][internal-comms] | Draft updates, newsletters, and other internal communications. |
| [jd-decoder](https://github.com/landedjobs/ai-job-hunt-os/tree/main/skills/jd-decoder) | Read a job posting for real requirements, salary signals, and ghost-listing risk before applying. |
| [keenable-web](https://github.com/keenableai/keenable-claude-plugin/tree/main/plugins/keenable/skills/keenable-web) | Search the web and read pages as markdown with cited sources through Keenable's hosted MCP server; keyless but rate-limited. |
| [kochab](https://github.com/btmoriarty/kochab/tree/main/skills/kochab) | Run a resume-based job search with tailored drafts, interview preparation, and pipeline tracking. |
| [listing-writer-lite](https://github.com/Temperbyte/temperbyte-skills./tree/main/skills/listing-writer-lite) | Turn rough property notes into MLS remarks and headlines with a fair housing language check. |
| [long-form-distribution](https://github.com/mrowean/long-form-distribution/tree/main/skills/distribute) | Cut LinkedIn, X, and Substack Notes posts from a published essay's own sentences and check each against the source. |
| [niubiskill](https://github.com/nathanskill/niubiskill/tree/main/skills/niubiskill) | Review business ideas and choose a next monetization test with explicit evidence and assumptions. |
| [no-slop](https://github.com/Byk3y/no-slop) | Review prose for vague attribution, promotional phrasing, repetitive structures, and other writing patterns. |
| [paperflow](https://github.com/jdfiss/zotero-obsidian-paperflow/tree/main/skills/paperflow) | Turn papers in a Zotero "To read" collection into Obsidian notes with your highlights, and add daily arXiv picks to Zotero. |
| [plain-spoken-american](https://github.com/williamcolegithub/plain-spoken-american) | Write in plain spoken American English: short sentences, common words, no British words or buzzwords. |
| [postemi-writing](https://github.com/norbertlevente/postemi-agent/tree/main/skills/postemi-writing) | Write social posts with ideas, hooks and each network's rules, check them, then schedule them with Postemi, which needs an account. AGPL-3.0. |
| [proposal-writer](https://github.com/aemt200-ux/proposal-writer) | Turn a client brief, call notes, or an email thread into a one-page proposal with scope, price options, timeline, and exclusions. |
| [prospeak](https://github.com/giorgiozamboni/prospeak) | Rewrite existing text for professional audiences with English and Italian register controls. |
| [proxmox-writing-style](https://github.com/msoltanov/Proxmox-Technical-Writing-Style-Skill/tree/master/skills/proxmox-writing-style) | Write, edit, and review Proxmox documentation with the Proxmox Technical Writing Style Guide rules. Unofficial. |
| [publora-post-ideas](https://github.com/publora-team/publora-post-ideas/tree/main/skills/publora-post-ideas) | Choose among three social-post angles, then draft the one the user selects. |
| [reading-analysis](https://github.com/shenquan520/reading-analysis) | Analyse English exam passages, answer choices, and recurring errors. Noncommercial license. |
| [renhua](https://github.com/jack-reson8/renhua/tree/main/plugins/renhua/skills/renhua) | Write Chinese posts in the author's casual voice (swap in your own), strip AI tells and add light humor. |
| [renwei](https://github.com/dbhosbu-dotcom/renwei) | Edit Chinese manuscripts for syntax, chapter rhythm, factual consistency, and generic prose. |
| [research-tracker](https://github.com/zhanglr77/research-tracker) | Track agent research as a question tree, hypotheses, preregistered experiments and an error log in a local HTML dashboard; written in Chinese. |
| [resume-claim-guard](https://github.com/korey2028-prog/resume-claim-guard) | Interviews candidates to lock a verified fact sheet before tailoring resumes to job descriptions. |
| [resume-studio](https://github.com/Sidgit11/resume-studio) | Maintain a career evidence corpus and tailor resumes to job requirements without inventing claims. |
| [sales-framework](https://github.com/KudoMetrics-Techologies-Private-Limited/sales-framework/tree/main/skills/sales-framework) | Review sales copy, pitches, and objections against a published persuasion framework. |
| [Say it plainly](https://github.com/adjustleads/provenskills-free-packs/tree/main/plain-writing/say-it-plainly) | Rewrite prose for a reader without changing its claims. Noncommercial license. |
| [seo-translator](https://github.com/Skillproofdev/seo-translator) | Localize content with market-specific registers while preserving keywords, links, and structure. |
| [shiji-tongjian-decisions](https://github.com/zhuyep/shiji-tongjian-decisions/tree/main/skills/shiji-tongjian-decisions) | Weigh a career or life choice against cited Shiji and Zizhi Tongjian cases, with quotes checked against the source text; written in Chinese. |
| [signs-of-ai](https://github.com/peopleworks/SignsofAI) | Edit English and Spanish writing patterns and interpret optional analysis-tool results with limits. |
| [small-business-seo-aeo](https://github.com/NomzS/small-business-seo-aeo/tree/main/skills/small-business-seo-aeo) | Diagnose why a small business site is missing from Google or AI search and get a prioritized, source-backed fix list. |
| [storytelling-for-startups](https://github.com/BSanroma/storytelling-for-startups/tree/main/skills/storytelling-for-startups) | Interview a founder one question at a time to find what changes for their users, then write startup narratives for each audience. |
| [structured-gist](https://github.com/domattioli/structured-gist/tree/main/skills/structured-gist) | Format explanations and process recaps as nested outlines for skimming. |
| [swedish_mentor](https://github.com/mh-mansouri/help_with_swedish/tree/master/swedish_mentor) | Plan Swedish practice with level-matched video, podcast, and speaking exercises. |
| [tldr](https://github.com/SurefireStudios/tldr/tree/main/skills/tldr) | Lead with a short summary while preserving full details and critical caveats. |
| [trade-show-prep](https://github.com/DataOrigin/trade-show-prep-skill/tree/main/skills/trade-show-prep) | Plan a B2B trade show, draft meeting requests, qualify booth leads, and write follow-ups. |
| [ukr-humanize](https://github.com/MaxKarasha/ukr-dev-kit/tree/main/skills/ukr-humanize) | Remove AI-writing tells from Ukrainian text: channel-aware markup, connector dashes, template sections; scanner and rewrite patterns. |
| [ultimate-humanizer](https://github.com/DrARaj/ultimate-humanizer) | Edit or audit prose against 91 numbered rules adapted from Wikipedia's Signs of AI writing and two humanizer skills, with a local lint script. |
| [unslop](https://github.com/MohamedAbdallah-14/unslop/tree/main/skills/unslop) | Rewrite prose to remove repeated AI writing patterns while preserving technical content. |
| [upwork-job-hunter](https://github.com/droopboop/flconsole-upwork-mcp/tree/main/skills/upwork-job-hunter) | Check new Upwork jobs through the flconsole MCP server, shortlist the ones that fit, and draft a proposal for review. |
| [zh-tw-humanizer](https://github.com/acchuang/zh-tw-humanizer) | Edit Traditional Chinese prose with Taiwan terminology and protected-fact rules. |

<a id="-meta-skills"></a>

### Meta Skills

| Skill | Use it to |
| --- | --- |
| [CERA Project Memory](https://github.com/miketepUR/cera-reasoning-harness) | Preserve project session maps and curate a shared index for later conversations. |
| [claude-memory-manager](https://github.com/jau123/claude-memory-manager) | Organize Claude Code auto-memory with placement rules, update guidance, and index-size checks. |
| [danshari-skill](https://github.com/swaylq/danshari-skill) | Audit installed skills and archive redundant ones after user approval, with a restore path. |
| [emulo](https://github.com/ohad6k/emulo/tree/main/.agents/skills/emulo) | Mine local agent-session history into a personal working profile after approving the scope and cost. |
| [feedback](https://github.com/luchasarie/feedback-loop/tree/main/skills/feedback) | Turn frustration with an agent into an evidence-backed improvement plan that changes nothing until you approve it. |
| [harness-retro](https://github.com/timini/harness-retro/tree/main/plugin/skills/harness-retro) | Mine past Claude Code transcripts for corrections and error loops, then propose CLAUDE.md, memory or hook fixes you approve. |
| [harness-stocktake](https://github.com/shimo4228/harness-stocktake) | Audit your Claude Code harness (skills, rules, agents, hooks, CLAUDE.md, ADRs) for stale or contradictory content and change only what you approve. |
| [prime-worker](https://github.com/alperiox/prime-worker) | Delegate multi-turn tasks to persistent local prime-agent worker sessions. |
| [prompt-sensei](https://github.com/Bloomurian/prompt-sensei/tree/main/prompt-sensei) | Review a prompt before it runs, pause costly requests and offer a cheaper rewrite plus one habit to practice. |
| [reap (skillreaper)](https://github.com/thousandflowers/skillreaper/tree/main/plugins/skillreaper/skills/reap) | Measure unused loaded context from local agent transcripts and review reversible cleanup. |
| [sijiao-skill](https://github.com/swaylq/sijiao-skill) | Build a stateful learning tutor with researched lessons, exercises, and spaced review. |
| [skill-creator][creator] | Create skills, evaluate them, and refine their descriptions. |
| [skill-freshness](https://github.com/kvozianov/skill-freshness) | Audit skills across Claude Code, Codex, Cursor and other agents for broken, outdated, duplicate or now built-in ones, with sources. |
| [skill-skill](https://github.com/jack-reson8/skill-skill/tree/main/plugins/skill-skill/skills/skill-skill) | Write skills that change the output, then lint them against the Agent Skills spec with a health score. |
| [skill-stocktake](https://github.com/shimo4228/skill-stocktake/tree/main/skills/skill-stocktake) | Audit installed skills and propose Keep, Improve, Update, Retire or Merge verdicts in one report you approve before any change is applied. |
| [skill-tuner](https://github.com/DENGYUFAN0/skill-forge/tree/main/skill-tuner) | Refine an installed skill through a small baseline, focused edits, and a rollback decision. |
| [skillwise](https://github.com/FoxOn2222/skillwise) | Pick the right skills per task and skip heavy ones (full methodologies, critic loops, long planning interviews) when they are not worth the tokens. |
| [subagent-driven-development][subagents] | Implement a plan through delegated tasks and review steps. |
| [task-observer](https://github.com/rebelytics/one-skill-to-rule-them-all) | Capture task friction and propose reviewed changes to reusable skills. |
| [template-skill][template] | Start a skill from a minimal `SKILL.md` template. |
| [whetstone](https://github.com/TbusOS/whetstone) | Distil session lessons into reviewable skill proposals with evidence and duplication checks. |
| [writing-skills][writing-skills] | Write and test skill instructions before distributing them. |

[Back to categories ↑](#browse-skills)

## Skill Collections

Browse these repositories when you want a related set of skills.

| Collection | Focus |
| --- | --- |
| [academic-translation-toolkit](https://github.com/Koloyaaa/academic-translation-toolkit) | Translate foreign academic handouts into Chinese HTML, DOCX or PPTX in four editions, keeping formulas; term lookups send single terms to Wikidata. |
| [Agent Primitives (ap)](https://github.com/xgbtxy/ap/tree/main/skills) | Tree-sitter AST symbol read/edit (incl. Solidity & Vyper), SQLite FTS5 log compression, headless CDP QA, and baton handoffs via pure-Rust CLI/MCP. |
| [Agents Handbook](https://github.com/0xrome/agentshandbook) | Playbooks for jobs done with agents: starting prompt, steps, human checkpoints and known failures; asks before posting run reports to its site. |
| [Anthropic skills](https://github.com/anthropics/skills) | Document processing, design, development, and skill examples. |
| [Arabic Creator Kit skills](https://github.com/moathalherani/arabic-creator-kit/tree/main/skills) | Arabic reel scripts, hooks, keyword captions, carousels, X threads, YouTube titles, comment replies, and brand pitches. |
| [ASOScan ASO Skills](https://github.com/ASOScan/aso-skills) | App Store and Google Play keyword research, ranks, competitor keywords, reviews and listing audits; data skills need a paid ASOScan API plan. |
| [Attritect AI kit](https://github.com/khaledkamara/attritect-ai-kit) | Build .NET 10 CRUD apps on Attritect: pages, lookups, rules, security, multi-tenancy, and Arabic/English translations. |
| [Awesome Agent Skills](https://github.com/khasky/awesome-agent-skills) | Code review, read-only security and performance audits, test writing, debugging, design docs, and git history work. |
| [Business Agent Skills](https://github.com/incredible-one/business-agent-skills) | 50 MIT-licensed business workflows for inbox, finance, sales, ops, HR, and founders with human approval gates. |
| [Car Rental Business Skills](https://github.com/sergebulaev/car-rental-skills) | Price exotic and Turo cars and scan competitors with the free CarRentalList MCP server; draft agreements, inspections, listings, review replies. |
| [claude-code-skills-zh](https://github.com/laolaoshiren/claude-code-skills-zh) | 22 Chinese-language skills for code review, READMEs, changelogs, API tests and skill translation, plus a list of 470+ skills, agents and plugins. |
| [claude-video-editing-skills](https://github.com/Viprasol-Tech/claude-video-editing-skills) | Local video editing: cut, caption, grade, mix and deliver reels, vlogs and podcasts with FFmpeg and Whisper. |
| [CorpusIQ Skills](https://github.com/CorpusIQ/corpusiq-claude-skills) | Answer metric questions, investor decks and monthly reviews from Stripe, QuickBooks, Shopify, HubSpot and GA4 via CorpusIQ's hosted MCP; 30-day trial. |
| [Croftweaver](https://github.com/karero/croftweaver) | Build, test and launch an Astro website on Cloudflare, then check its SEO and, with your own AI API keys, whether AI answers name it. |
| [dspv/skills](https://github.com/dspv/skills) | Plan checks, code review, loop detection, session cost, token use, worktrees, handoff, resume, and memory. |
| [Event Sponsorship Skills](https://github.com/rdoyle99/event-sponsorship-skills) | Find sponsors for an event, price packages, draft a prospectus, vet a trade show and budget a booth on live ConferenceDB data. |
| [Firmable GTM skills](https://github.com/Firmable/firmable-mcp-gtm-skills) | Account briefs, lookalike prospect lists, CRM hygiene and market sizing across 22 skills; needs a Firmable account, some lookups spend credits. |
| [GABBE](https://github.com/andreibesleaga/GABBE) | Take a feature from spec to tested code through gated lifecycle phases, with human approval points. Skills are CC BY-SA 4.0. |
| [Hermoso marketing skills](https://github.com/hermoso-ai/marketing-skills) | Ad hooks, UGC ad scripts, ad copy frameworks, ad-library research, competitor ad teardowns, campaign analysis, and platform specs. |
| [iArt Motion Skills](https://github.com/iart-ai/motion-skills) | Make explainer, chart, infographic, lower-third, b-roll, Remotion and launch videos in code, plus motion timing and art-direction guides; 10 skills. |
| [Language Learning Skills](https://github.com/liknenS/language-learning-skills) | Vocabulary with spaced repetition, pronunciation drills, role-play, lessons, study plans, and exam prep; optional Talkfirst connector. |
| [Leadsets GTM skills](https://github.com/leadsets/leadsets-skills) | Build prospect lists, enrich and verify work emails, and research accounts via the Leadsets API; site scraping needs a paid add-on. |
| [Learn Magic skills](https://github.com/learnmagic-ai/skills) | Eight beginner skills: plan checks (premortem, stress-test, canopy), project briefs, output checks, feedback lists, fact checks and page SEO. |
| [lookbk-skills](https://github.com/lookbkdev/lookbk-skills) | Title videos, an 8-bit promo, a slide deck, OG images, a diagram, and landing pages, rendered locally. |
| [Marketing Prompt Hub Skills](https://github.com/zaraonrecord/claude-marketing-skills) | Brand voice, SERP briefs, competitor teardowns, performance readouts, and slop and claims checks for marketers. |
| [Materials Simulation Skills](https://github.com/HeshamFS/materials-simulation-skills) | 24 skills for computational materials science, numerical stability, solvers, meshing, V&V, and HPC workflows. |
| [npmscan-skills](https://github.com/salemalem/npmscan-mcp-plugin/tree/main/skills) | Audit npm dependencies, vet packages, gate dependency PRs, and run incident playbooks; sends manifests, lockfiles, or SBOMs to npmscan.com's free MCP. |
| [OutcomeKit free skills](https://github.com/webshark/outcomekit-free-agent-skills) | Meeting prep briefs, weekly founder updates, and weekly metrics summaries for founders and small teams. |
| [Paid Media Skills](https://github.com/SHAHINOOOO/claude-paid-media-skills) | Ad account audits, wasted spend, budget pacing, tracking QA, creative fatigue, cross-platform transfers, and weekly reports. |
| [PersonaXpand Social Media Skills](https://github.com/hayat-nextoriainfotech/social-media-skills) | Draft comment and DM replies in your voice, triage an inbox, and plan posts from pasted text; the PersonaXpand connector is optional. |
| [Personify Video Skills](https://github.com/personify-gg/personify-video-skills) | Plan short-form video from a brand's site: 5-hook UGC matrices, creator scripts, HTML/CSS overlays, reel QA; optional paid Personify rendering. |
| [Plugin Stack](https://github.com/theopenapps/plugin-stack) | Submission checks, listing copy, discoverability audits, widget critique and competitor tracking for AI plugins on OpenApps data; Pro adds history. |
| [pm-os](https://github.com/avinashgaurav/pm-os/tree/main/plugin) | PRDs, user stories, OKRs, prioritization, funnel reads, competitor profiles, launch checklists and exec updates; prompts label assumed figures. |
| [roamseo](https://github.com/roamseo/roamseo-plugins) | 13 SEO skills: keyword research, site audits, Google rank tracking and link prospects through RoamSEO's hosted MCP; needs an account and paid credits. |
| [rstack](https://github.com/robfold/rstack) | Claude Code workflow skills for specs, debugging with a failing test, PR proof and decisions, plus Korean writing skills. |
| [Rush skills](https://github.com/phnx-labs/rush-mcp/tree/main/plugins/rush-cloud/skills) | Hand tasks to agents in Rush's hosted cloud for PRs, reviews, reports or files; needs a Rush account and, after a free trial, your own model account. |
| [SaaS Marketing Agents](https://github.com/shalintripathi/saas-marketing-agents) | Plan B2B SaaS marketing campaigns and review assets with 97 role agents and one orchestrator; unproven claims come back as `[NEEDS INPUT]`. |
| [Sadaaaaa/asomap-claude-plugins](https://github.com/Sadaaaaa/asomap-claude-plugins) | App Store Optimization workflows on your keyword ranks, competitors and reviews through ASOMap's hosted MCP tools; needs an ASOMap account. |
| [Sales Engineering Skills](https://github.com/jacobtop-tcg/sales-engineering-skills) | Presales deal work: Proof of Value plans, MEDDICC qualification, mutual action plans, pre-call plans and stage exit criteria. |
| [SEO Skills](https://github.com/mirackacmazcom/seo-skills) | Answer SEO questions from the Google leak, patents, Search docs and Google staff statements, with citations; searches run on the seoskills.io API. |
| [Superpowers](https://github.com/obra/superpowers) | Planning, testing, debugging, and development workflows. |
| [adologyai/content-intelligence-plugin](https://github.com/adologyai/content-intelligence-plugin) | Competitive ad research, brand tracking, and audience analysis through Adology hosted MCP tools. |
| [Affiliate Skills](https://github.com/Affitor/affiliate-skills) | Affiliate research, content, distribution, and analytics. |
| [Agent Skills English Productivity Pack](https://github.com/alapha888/agent-skills-en) | Meeting notes, proofreading, research, code review, and commit messages. |
| [agent-pilot-skills](https://github.com/babyGao/agent-pilot-skills) | Cross-model review, parallel research, outbound sales, illustrations, and Chinese-platform workflows. |
| [agentsvc.io skills](https://github.com/agentsvc/skills) | Speech to text, web pages to Markdown, email checks, token safety, and document text through paid agentsvc.io APIs. |
| [AI sales skills](https://github.com/Marchenko-sales/ai-sales-skills) | Company research, sales qualification, and business outreach workflows in Russian. |
| [aigent-OS](https://github.com/wrg32786/aigent-os) | Persistent vault memory, session routines, delegation, hooks, and local maintenance workflows. |
| [Baodao skills](https://github.com/tahodev/baodao-skill) | Taiwan public-service lookups for invoices, weather, alerts, transit, and public data. |
| [Bestax skills](https://github.com/allxsmith/bestax-skills) | Build React apps with Bestax on Bulma v1: forms, layouts, theming, icons, CSS size, and migration, plus a local MCP server. |
| [ChatCrystal](https://github.com/ZengLiangYi/ChatCrystal/tree/main/skills) | Local memory recall and writeback for coding sessions. |
| [Chisanan232/requirement-zero](https://github.com/Chisanan232/requirement-zero) | Review requirement necessity and audit whether existing code still earns its upkeep. |
| [claude-fable-5-skills](https://github.com/kpab/claude-fable-5-skills) | Effort calibration, scope control, and subagent orchestration. |
| [claude-skills-founder](https://github.com/emotixco/claude-skills-founder) | Validate a startup idea, research competitor pricing with sources, scope an MVP, and draft a pitch deck. |
| [Cogny Marketing Skills](https://github.com/cognyai/claude-code-marketing-skills) | Marketing audits and copywriting; live account integrations require a Cogny subscription. |
| [Cowork Tasks](https://github.com/sabbah13/cowork-tasks) | Create and triage a local task board from authorized Cowork connectors; includes prioritization and board-review skills. |
| [CreatorSkills Free Skills](https://github.com/calebvbi/creatorskills-free-skills) | Blog outlines, short-video scripts, show notes, chapters, newsletter planning, and social copy. |
| [dbhq-uk/marketplace](https://github.com/dbhq-uk/marketplace) | Remote diagnostics, code search, repository checks, research, writing, and work-service integrations. |
| [Design Engineer Skills](https://github.com/modeinspect/design-engineer-skills) | Repo setup, component impact, visual QA, reviewable UI pull requests, design review of PRs and design system scoring for designers. |
| [DurdeuVlad/persona-write](https://github.com/DurdeuVlad/persona-write) | Persona-based drafting, rewriting, sample-based voice extraction, and independent review. |
| [E-commerce skills](https://github.com/mardab96/ecommerce-claude-skills) | Review checkout, product content, margin, inventory, retention, and disputes from store data. |
| [Growth Cab GTM Skills](https://github.com/federicodon/growthcab-gtm-skills) | Sending-domain checks, cold-email grading, lead-list QA, and meeting benchmarks. |
| [iOS agents and skills](https://github.com/apexbymanish/claude-ai-agents-ios) | Swift/iOS implementation, testing, accessibility, performance, security, and release checks. |
| [Kudosity skills](https://github.com/kudosity/skills) | SMS, MMS, WhatsApp, RCS, contact lists, and delivery webhooks through Kudosity. |
| [Kurashi skills](https://github.com/tahodev/kurashi-skill) | Japan public-service lookups for weather, alerts, holidays, taxes, and libraries. |
| [leechen298/Code2Skill](https://github.com/leechen298/Code2Skill) | Extract source-based agent tools and independently review generated workflow and source fidelity. |
| [Lesile-Yin/agent-skills](https://github.com/Lesile-Yin/agent-skills) | Prompt engineering, multi-lens reviews, token budgets, and batch PowerPoint automation. |
| [Linked API Skills](https://github.com/Linked-API/linkedin-skills) | Read and manage LinkedIn profiles and lead pipelines through Linked API; requires configured credentials. |
| [Mamba Labs Skills](https://github.com/mambalabsdev/mamba-labs-skills) | Prospect research, CRM operations, email deliverability, and go-to-market workflows; some use Apify. |
| [MarchTalk/ai-content-skills](https://github.com/MarchTalk/ai-content-skills) | Chinese concept analysis, conversation-to-draft organization, and source-based content review. |
| [Marketing Skills](https://github.com/coreyhaines31/marketingskills) | SEO, copywriting, email, pricing, advertising, and analytics. |
| [mblode/agent-skills](https://github.com/mblode/agent-skills) | UI, typography, developer experience, documentation, review, and release workflows. |
| [minxnnu-cloud/make-new-things](https://github.com/minxnnu-cloud/make-new-things) | Claude/Codex visual handoffs, representative frame approval, rework limits, and skill-tree sync. |
| [Nero1688/claude-academic-skills](https://github.com/Nero1688/claude-academic-skills) | Academic planning, literature checks, research methods, and replication workflows; mixed licenses. |
| [noizai/skills](https://github.com/noizai/skills) | Text-to-speech dubbing and companion voice presets. |
| [NotFair](https://github.com/nowork-studio/notfair-plugin) | SEO, search visibility, advertising, and analytics workflows with service-specific MCP integrations. |
| [Novu skills](https://github.com/novuhq/skills) | Build Novu notification workflows, inboxes, preferences, and hosted agent channels. |
| [Ontoly skills](https://github.com/0xsarwagya/ontoly/tree/main/skills) | Architecture, dependency, refactoring, and documentation workflows grounded in Ontoly graph evidence. |
| [Pathmode](https://github.com/pathmodeio/claude-plugin) | Turn product ideas into intent specifications, challenge assumptions, and verify implementation evidence. |
| [prompt-to-asset](https://github.com/MohamedAbdallah-14/prompt-to-asset) | Route image briefs, create software assets, and export platform bundles through a CLI and MCP server. |
| [RouterBase Agent Skills](https://github.com/zenlee123/routerbase-agent-skills) | Integrate the RouterBase gateway, choose models, and handle media-generation API jobs; requires a RouterBase key. |
| [Sequenzy skills](https://github.com/Sequenzy/skills) | Run lifecycle, campaign, and transactional email work through the Sequenzy CLI or MCP server; requires a Sequenzy account. |
| [Shipwise](https://github.com/harmansidhudev/shipwise) | Plan and review webapp launches across validation, design, architecture, quality, security, and operations. |
| [sjh9714/skill-receipts](https://github.com/sjh9714/skill-receipts) | Small code-scope and reproduction-first skills with published admission and rejection evidence. |
| [suede-creator-skills](https://github.com/JasonColapietro/suede-creator-skills) | Code quality, design, marketing, and shipping. |
| [superseo-skills](https://github.com/inhouseseo/superseo-skills) | SEO audits, content writing, and link building. |
| [Systematic Review Skills](https://github.com/pinjun99/systematic-review-skills) | Health-intervention systematic reviews from protocol to PRISMA reporting, with human approval at five milestones. |
| [Taskade skills](https://github.com/taskade/skills) | Plan, check and fix Taskade Genesis apps, AI agents and automations through the hosted Taskade MCP server; AI builds need a paid plan's credits. |
| [taste-engineering](https://github.com/frde4c/taste-engineering) | Record your defaults, put irreversible actions behind checks, agree on a goal brief, keep a failure ledger, and test which instructions to delete. |
| [Vibe Coding Rules skills](https://github.com/getvibekits/vibe-coding-rules/tree/main/skills) | Explain errors, add a page, commit, review changes, apply design rules, guard database changes, and run an SEO check. |
| [VibeFounder](https://github.com/useCallback/vibefounder-skills) | Customer discovery, pricing, sales, fundraising, hiring, and US company setup for startup founders. |
| [Wondel.ai Skills](https://github.com/wondelai/skills) | Apply product, UX, marketing, and software frameworks from published books and style guides. |
| [writing-with-agents](https://github.com/Jeffallan/writing-with-agents) | Draft, structure, edit, and review prose with the Madman, Architect, Carpenter, Judge method; includes SEO, rubric, and research intake skills. |
| [Yazhi skills](https://github.com/yazhi-lem/yazhi-skills) | 144 skills for a Tamil-first, self-hosted stack: engineering pipeline, Tamil language, security review, design, and ops workflows. |
| [YouTube Skills](https://github.com/sergebulaev/youtube-skills) | Draft YouTube titles, descriptions, hooks, thumbnail briefs, and upload plans; optional Publora publishing. |
| [YYLO skills](https://github.com/yylo-dev/yylo-skills) | Manage tasks, artifacts, benchmarks, and durable work records through the YYLO CLI. |
| [Zabbix AI Skills](https://github.com/initMAX/zabbix-ai-skills) | Zabbix status, incident history, host investigation, graphs, reports, capacity, and audits through the Zabbix MCP Server. |
| [ZeroBounce skills](https://github.com/zerobounce/zerobounce-mcp/tree/main/skills) | Validate and clean email lists, find business emails, and run inbox placement and warmup through ZeroBounce's MCP server; spends paid account credits. |
| [zh-skills](https://github.com/attnstack/zh-skills) | Fourteen Chinese-language developer writing skills: weekly reports, PR and commit messages, code review, SQL tuning, postmortems and official notices. |
| [ziva-sh/godot-skills](https://github.com/ziva-sh/godot-skills) | Godot 4 skills: Godot 3 to 4 API pitfalls, TileMapLayer, Control layout, signals, scene organization, and checking GDScript with Godot's CLI. |

<a id="how-to-install-skills"></a>

## Quick Start

Install Anthropic's document skills in Claude Code from your terminal.

```bash
claude plugin marketplace add anthropics/skills
claude plugin install document-skills@anthropic-agent-skills
```

Provide a PDF, then ask Claude to extract its form fields. Compare the result
with your file. [Read Anthropic's installation guide][anthropic-install].

<details>
<summary><strong>Other collections, standalone skills, and updates</strong></summary>

Use each source repository's install guide. Collections may ship as plugins,
individual folders, or both. Choose one route for each collection.

For a standalone Claude Code skill, put its folder in
`~/.claude/skills/<skill-name>/` for personal use, or
`.claude/skills/<skill-name>/` for one project. Keep `SKILL.md` and its supporting
files together. See the [Claude Code skill guide][skill-guide].

Follow the [plugin update guide][plugin-updates] for plugin installs.
For standalone folders, use the source repository's update instructions.
Cloning this directory does not install the listed skills.

</details>

## FAQ

<a id="what-are-skills"></a>

<details>
<summary><strong>What is a skill?</strong></summary>

A skill is a folder containing instructions in `SKILL.md`, with optional
scripts and resources. Claude loads it when relevant to a task, or you can
invoke it directly. See the [skill guide][skill-guide].

</details>

<details>
<summary><strong>Does every skill work in every Claude app?</strong></summary>

The format is shared, but tools and installation differ by host. A Claude Code
plugin does not install itself in Claude.ai or the API. Check the source's
supported environments and [Anthropic's separate install routes][anthropic-install].

</details>

<a id="skills-vs-mcp-vs-system-prompts"></a>

<details>
<summary><strong>Skills, MCP, or project instructions?</strong></summary>

| You need | Use |
| --- | --- |
| A repeatable task or workflow | [Skills][skill-guide] |
| Access to an external service or tool | [Model Context Protocol (MCP)][mcp-guide] |
| Conventions Claude reads for a project | [Project instructions][memory-guide] |

</details>

<details>
<summary><strong>Are the listed skills tested or audited?</strong></summary>

This is a community directory, not a certification program. Read the source
instructions and scripts, then try the skill on a task whose result you can
check. Report broken links or incorrect descriptions through [issues][suggest].

</details>

<details>
<summary><strong>Can I create or contribute a skill?</strong></summary>

Start with [skill-creator][creator] or the [template][template]. To add a
listing, follow the [contribution guide](CONTRIBUTING.md).

</details>

## Skill ideas

These are requests for contributions, not skills you can install.
Know an implementation? [Suggest its source][suggest].

<details>
<summary><strong>Browse ideas by category</strong></summary>

| Category | Ideas awaiting a source |
| --- | --- |
| Testing | e2e-testing-skill, snapshot-testing |
| Debugging | performance-profiling |
| Development | api-development, database-migration, refactoring-patterns |
| Security & performance | security-review, dependency-audit, performance-optimization, load-testing |
| Documentation | documentation-generator, changelog-automation, ci-cd-integration |
| Media | video-editing-helper |
| Data | data-visualization, sql-query-builder, csv-processing |
| Writing | research-assistant, technical-writing |

</details>

<details>
<summary><strong>Looking for an entry from an older version of this list?</strong></summary>

Some entries now live inside other skills or use a different name.

| Earlier entry | Current source |
| --- | --- |
| artifacts-builder | [web-artifacts-builder][artifacts] |
| condition-based-waiting | [Supporting guide in systematic-debugging][waiting] |
| defense-in-depth | [Supporting guide in systematic-debugging][defense] |
| root-cause-tracing | [Supporting guide in systematic-debugging][tracing] |
| testing-skills-with-subagents | [Supporting guide in writing-skills][testing-skills] |
| testing-anti-patterns, sharing-skills | No standalone skill found in the [current Superpowers catalog][superpowers-catalog]. |

</details>

## Resources

- [Claude Code skill guide][skill-guide]
- [Agent Skills specification](https://agentskills.io/specification)
- [How Anthropic designed Skills][skills-deep-dive]
- [Skills announcement](https://www.anthropic.com/news/skills)
- [Simon Willison on Claude Skills][simon-skills]
- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)
- [awesome-claude](https://github.com/alvinunreal/awesome-claude)
- [Claude Skills Hub](https://claudeskills.info/)
- [Claudebin](https://claudebin.com) and its
  [source](https://github.com/wunderlabs-dev/claudebin.com/)
- [Hypit video guide](https://hypit.video/guides/how-to-clone-a-video/): walks
  through planning and rendering a video from a reference format.
-
  [awesome-claude-code-hooks](https://github.com/loqimean/awesome-claude-code-hooks):
  Related directory of Claude Code hook workflows.
- [500k.io Skills Bank](https://500k.io/skills): Related directory of skills,
  MCP servers, GPTs, and agent tools.
- [PolySkill](https://polyskill.ai): Skill registry and CLI with [public
  source](https://github.com/MrSpacemann/polyskill).
- [Claude Skills 中文市集](https://claudeskill.me): Read Chinese-language tutorials
  for Claude skills and plugins.

<a id="contributors"></a>

## Contributing

Add a skill, fix a link, or improve a description. Read the
[contribution guide](CONTRIBUTING.md), then open a pull request.

Built with contributions from the [community][contributors], including skills
from [Anthropic](https://github.com/anthropics/skills) and
[obra](https://github.com/obra/superpowers).
Maintained by [Karan Bansal](https://karanbansal.in) · [Blog][blog].

## License

[MIT](LICENSE) covers this directory. Each listed skill has its own license.

[pdf]: https://github.com/anthropics/skills/tree/main/skills/pdf
[docx]: https://github.com/anthropics/skills/tree/main/skills/docx
[pptx]: https://github.com/anthropics/skills/tree/main/skills/pptx
[xlsx]: https://github.com/anthropics/skills/tree/main/skills/xlsx
[webapp-testing]: https://github.com/anthropics/skills/tree/main/skills/webapp-testing
[mcp-builder]: https://github.com/anthropics/skills/tree/main/skills/mcp-builder
[artifacts]: https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder
[algorithmic-art]: https://github.com/anthropics/skills/tree/main/skills/algorithmic-art
[canvas-design]: https://github.com/anthropics/skills/tree/main/skills/canvas-design
[slack-gif-creator]: https://github.com/anthropics/skills/tree/main/skills/slack-gif-creator
[brand-guidelines]: https://github.com/anthropics/skills/tree/main/skills/brand-guidelines
[internal-comms]: https://github.com/anthropics/skills/tree/main/skills/internal-comms
[creator]: https://github.com/anthropics/skills/tree/main/skills/skill-creator
[template]: https://github.com/anthropics/skills/tree/main/template
[tdd]: https://github.com/obra/superpowers/tree/main/skills/test-driven-development
[debugging]: https://github.com/obra/superpowers/tree/main/skills/systematic-debugging
[verification]: https://github.com/obra/superpowers/tree/main/skills/verification-before-completion
[brainstorming]: https://github.com/obra/superpowers/tree/main/skills/brainstorming
[executing-plans]: https://github.com/obra/superpowers/tree/main/skills/executing-plans
[finishing]: https://github.com/obra/superpowers/tree/main/skills/finishing-a-development-branch
[receiving-review]: https://github.com/obra/superpowers/tree/main/skills/receiving-code-review
[requesting-review]: https://github.com/obra/superpowers/tree/main/skills/requesting-code-review
[worktrees]: https://github.com/obra/superpowers/tree/main/skills/using-git-worktrees
[writing-plans]: https://github.com/obra/superpowers/tree/main/skills/writing-plans
[subagents]: https://github.com/obra/superpowers/tree/main/skills/subagent-driven-development
[writing-skills]: https://github.com/obra/superpowers/tree/main/skills/writing-skills
[waiting]: https://raw.githubusercontent.com/obra/superpowers/main/skills/systematic-debugging/condition-based-waiting.md
[defense]: https://raw.githubusercontent.com/obra/superpowers/main/skills/systematic-debugging/defense-in-depth.md
[tracing]: https://raw.githubusercontent.com/obra/superpowers/main/skills/systematic-debugging/root-cause-tracing.md
[testing-skills]: https://raw.githubusercontent.com/obra/superpowers/main/skills/writing-skills/references/testing-skills-with-subagents.md
[superpowers-catalog]: https://github.com/obra/superpowers/tree/main/skills
[anthropic-install]: https://github.com/anthropics/skills#try-in-claude-code-claudeai-and-the-api
[skill-guide]: https://code.claude.com/docs/en/skills
[plugin-updates]: https://code.claude.com/docs/en/discover-plugins#keep-plugins-updated
[mcp-guide]: https://code.claude.com/docs/en/mcp
[memory-guide]: https://code.claude.com/docs/en/memory
[skills-deep-dive]: https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
[simon-skills]: https://simonwillison.net/2025/Oct/16/claude-skills/
[suggest]: https://github.com/karanb192/awesome-claude-skills/issues/new/choose
[contributors]: https://github.com/karanb192/awesome-claude-skills/graphs/contributors
[blog]: https://karanbansal.in/blog/

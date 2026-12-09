# ai-dev-standards

Andrew's reusable AI development standards, skills and learning references.

## Start here — what is what?

| File | Label | What it does |
| --- | --- | --- |
| [AGENTS.md](AGENTS.md) | Agent entry instructions | Tells a coding agent when to load relevant skills and standards |
| [Design skill](skills/design-polished-websites/SKILL.md) | Instructions the AI follows | Chooses art direction, builds the page and checks visual quality |
| [Original design resources](skills/design-polished-websites/references/resources.md) | Resources and selection rules | Explains each website, what the AI learns from it and when to use it |
| [UI creation guide](skills/design-polished-websites/references/ui-creation-resources.md) | Components, charts and effects | Explains the second reel's five resources and automatic selection |
| [Original video notes](skills/design-polished-websites/references/source-instagram-reel.md) | Source and provenance | Links the reel, names its creator and records verification |

## Collection 1 — five original design websites

**[Watch the original Instagram reel](https://www.instagram.com/reel/Dck7FxNT2wX/)** by buildwaleesh. All five names verified on 2026-11-14.

| ID | Website | Use |
| --- | --- | --- |
| 01 | [Watermelon UI](https://ui.watermelon.sh/) | Components and page sections |
| 02 | [Manus](https://manus.im/) | AI website building and prototype workflow |
| 03 | [Realtime Colors](https://www.realtimecolors.com/) | Colour palette and typography |
| 04 | [React Spring](https://www.react-spring.dev/) | React animation and interactions |
| 05 | [Godly / Recent](https://recent.design/) | Design inspiration and layout direction |

One design skill coordinates these five resources. The AI selects what suits the project; it does not have to use every website.

## Collection 2 — UI components, charts and effects

**[Original reel by bendoescareer](https://www.instagram.com/reel/DgsPI-QRaj1/)** — five recommendations confirmed from its caption on 2026-12-09.

[Read the UI creation guide](skills/design-polished-websites/references/ui-creation-resources.md) for each resource's purpose, AI instructions, use/skip rules, reusable prompts and verification checks.

| ID | Resource | Purpose |
| --- | --- | --- |
| UI-01 | [Aceternity UI](https://ui.aceternity.com/) | Animated cards and sections |
| UI-02 | [React Bits](https://reactbits.dev/) | Text, pointer and background effects |
| UI-03 | [21st.dev](https://21st.dev/) | Hero and component discovery |
| UI-04 | [Apache ECharts](https://echarts.apache.org/) | Dashboard charts |
| UI-05 | [Unicorn Studio](https://www.unicorn.studio/) | Interactive visual scenes |

The design skill now directs the AI to assess this collection automatically during UI creation. It chooses relevant resources; it does not install all five.

## Use in a project

Give your coding agent access to this repository and ask:

> Read skills/design-polished-websites/SKILL.md and its referenced resources. Apply it to this project, choose the best design direction and relevant resources automatically, and implement my idea.

Copy the complete skill folder into the agent's supported skill directory, or explicitly point it to a checkout it can read. A GitHub URL alone does not install instructions in every AI tool. The installed ChatGPT skill and this repository are independent copies; updates are not automatically synchronized.

## Traffic readiness — performance and scalability

[Traffic-readiness guide](standards/traffic-readiness.md) records the next Instagram post's five checks: database queries, caching, images, load testing and rate limiting. Each includes the post's statement, suggested fix, practical AI instructions and verification requirements.

**[Original Instagram post](https://www.instagram.com/p/DfHhUHxjT-I/)** — documented from the six supplied screenshots.

> Read AGENTS.md and standards/traffic-readiness.md. Review this project against all five checks, choose suitable fixes for our stack, and implement and verify the applicable changes.

## Add future learning

Label each addition with its purpose, original source, review date, practical instructions, suitable uses and verification status. Preserve existing project requirements and keep secrets or private client material out of this repository.

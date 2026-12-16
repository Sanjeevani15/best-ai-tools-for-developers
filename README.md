# Best AI Tools for Developers

A curated, opinionated list of the AI tools that are actually worth a developer's time, from coding agents and AI editors to code review, testing, docs, model APIs and running models on your own machine.

Every tool here was checked against its official site or a recent, dated source in **December 2026**. AI tooling changes fast, so each entry keeps to what matters when you are choosing: what it does, who it is best for, how it is priced, and where to find it.

> **Last checked:** December 2026 · **Tools listed:** 73

---

## Contents

- [Quick picks](#quick-picks)
- [How to read this list](#how-to-read-this-list)
- [1. Coding agents (terminal and cloud)](#1-coding-agents-terminal-and-cloud)
- [2. AI assistants inside your editor](#2-ai-assistants-inside-your-editor)
- [3. AI-native IDEs](#3-ai-native-ides)
- [4. AI code review](#4-ai-code-review)
- [5. Testing and QA](#5-testing-and-qa)
- [6. Docs and codebase understanding](#6-docs-and-codebase-understanding)
- [7. Design-to-code and app builders](#7-design-to-code-and-app-builders)
- [8. Model APIs, gateways and SDKs](#8-model-apis-gateways-and-sdks)
- [9. Running models locally](#9-running-models-locally)
- [10. LLM observability and evals](#10-llm-observability-and-evals)
- [11. Everyday AI for research and thinking](#11-everyday-ai-for-research-and-thinking)
- [What changed in 2026](#what-changed-in-2026)
- [How to choose](#how-to-choose)
- [Contributing](#contributing)
- [License](#license)

---

## Quick picks

Not sure where to start? These cover most developers.

| If you want... | Start with |
|---|---|
| An agent that can work through a whole task in your repo | [Claude Code](#1-coding-agents-terminal-and-cloud) or [OpenAI Codex](#1-coding-agents-terminal-and-cloud) |
| An AI editor that feels familiar if you use VS Code | [Cursor](#3-ai-native-ides) |
| Solid help without leaving your current IDE | [GitHub Copilot](#2-ai-assistants-inside-your-editor) or [JetBrains AI](#2-ai-assistants-inside-your-editor) |
| Open source and bring-your-own-key | [Cline](#2-ai-assistants-inside-your-editor), [opencode](#1-coding-agents-terminal-and-cloud) or [Aider](#1-coding-agents-terminal-and-cloud) |
| A second reviewer on every pull request | [CodeRabbit](#4-ai-code-review) or [Greptile](#4-ai-code-review) |
| A UI prototype from a prompt or a Figma file | [v0](#7-design-to-code-and-app-builders) or [Figma Make](#7-design-to-code-and-app-builders) |
| Models that never leave your laptop | [Ollama](#9-running-models-locally) or [LM Studio](#9-running-models-locally) |
| One API key for many models | [OpenRouter](#8-model-apis-gateways-and-sdks) |

---

## How to read this list

**Pricing labels**

| Label | Meaning |
|---|---|
| **Free** | No paid tier needed for normal use |
| **Freemium** | A free tier exists, with paid plans for more usage or features |
| **Paid** | No meaningful free tier (trials may exist) |
| **Open source** | Source is public; usually free, and you pay your model provider (**BYOK** = bring your own key) |
| **Usage-based** | You pay for what you use, often per token or per credit |

Prices are the starting individual plan in US dollars where the vendor publishes one. Most tools now meter usage with credits on top of a plan, so check the vendor's pricing page before you commit.

---

## 1. Coding agents (terminal and cloud)

Agents that plan, edit files, run commands and tests, and work through multi-step tasks. Most run in your terminal; some also run in the cloud and open pull requests for you.

| Tool | What it does | Best for | Pricing |
|---|---|---|---|
| [Claude Code](https://www.anthropic.com/claude-code) | Anthropic's agentic coding tool for the terminal, IDE and web | Large, multi-file changes and long tasks in real codebases | Paid · included with Claude Pro ($20/mo) and up, or API |
| [OpenAI Codex](https://openai.com/codex) | OpenAI's coding agent, as an open source CLI, IDE extension and cloud agent | Developers already on ChatGPT plans; parallel cloud tasks | Freemium · included in ChatGPT plans, or API key |
| [Devin](https://devin.ai) | Cognition's autonomous cloud engineer that works from tickets and opens PRs | Delegating well-scoped backlog tasks | Freemium · Pro $20/mo |
| [Google Antigravity CLI](https://antigravity.google) | Google's terminal agent, the successor to Gemini CLI for individual users | Gemini users who want a free terminal agent | Free · or BYOK |
| [Amp](https://ampcode.com) | Sourcegraph's coding agent for the terminal and editors | Teams that want frontier models with no markup | Usage-based · pay as you go |
| [opencode](https://opencode.ai) | Open source terminal agent that works with many model providers | Provider freedom and a polished terminal UI | Open source · BYOK |
| [Goose](https://github.com/block/goose) | Open source, extensible agent, now under the Linux Foundation | Local-first workflows and custom MCP extensions | Open source · BYOK |
| [OpenHands](https://www.all-hands.dev) | Open source platform for running software agents, self-hosted or in the cloud | Teams that want to self-host an agent platform | Open source · BYOK |
| [Aider](https://aider.chat) | Long-running open source pair programmer in the terminal, git-native | Small, reviewable commits with any model | Open source · BYOK |
| [Warp](https://www.warp.dev) | AI-first terminal with built-in agents and cloud agent orchestration | Developers who live in the terminal | Freemium · Build $20/mo |

## 2. AI assistants inside your editor

Extensions and built-in assistants for the editor you already use: completions, chat, and agent modes.

| Tool | What it does | Best for | Pricing |
|---|---|---|---|
| [GitHub Copilot](https://github.com/features/copilot) | Completions, chat, agent mode, a CLI and a cloud coding agent across major IDEs | Teams already on GitHub; the safest default | Freemium · Pro $10/mo |
| [Cline](https://cline.bot) | Open source agent for VS Code and JetBrains that asks before it acts | Full control over models and every step | Open source · BYOK |
| [Kilo Code](https://kilo.ai) | Open source coding agent extension with a no-markup model gateway | BYOK users who want many models in one place | Open source · BYOK or gateway at cost |
| [Augment Code](https://www.augmentcode.com) | Agent and completions built around deep context on large codebases | Big, older monorepos | Paid · from $20/mo |
| [Tabnine](https://www.tabnine.com) | Privacy-focused assistant with on-premise deployment and custom models | Regulated companies that need code to stay in-house | Freemium · enterprise plans |
| [JetBrains AI](https://www.jetbrains.com/ai/) | AI Assistant and the Junie agent, built into IntelliJ, WebStorm, PyCharm and others | Developers who prefer JetBrains IDEs | Freemium · Pro $10/mo |

## 3. AI-native IDEs

Editors built around AI from the ground up, where the agent is a first-class part of the workflow.

| Tool | What it does | Best for | Pricing |
|---|---|---|---|
| [Cursor](https://cursor.com) | VS Code-based AI editor with tab completion, agents and background agents | The most popular all-round AI editor | Freemium · Pro $20/mo |
| [Devin Desktop](https://devin.ai) | Cognition's AI editor, formerly Windsurf, with the Cascade agent | Former Windsurf users and Devin customers | Freemium · Pro $20/mo |
| [Google Antigravity](https://antigravity.google) | Google's agent-first development platform with a desktop app, CLI and SDK | Running several agents in parallel with Gemini models | Freemium · higher limits with Google AI plans |
| [Kiro](https://kiro.dev) | AWS's agentic IDE and CLI built around spec-driven development; replaces Amazon Q Developer | Teams that want specs, plans and tests before code | Freemium · Pro $20/mo |
| [Zed](https://zed.dev) | Fast, open source editor written in Rust, with agents and edit predictions | Speed, collaboration and BYOK models | Freemium · Pro $10/mo |

## 4. AI code review

Bots and platforms that review pull requests, catch bugs and enforce standards before a human looks.

| Tool | What it does | Best for | Pricing |
|---|---|---|---|
| [CodeRabbit](https://www.coderabbit.ai) | Line-by-line AI reviews on GitHub, GitLab and in the IDE | Fast setup and detailed PR summaries | Freemium · Pro $24/user/mo (annual) |
| [Greptile](https://www.greptile.com) | Reviews PRs with context from the whole codebase | Catching bugs that span files | Freemium · usage-based |
| [Cursor Bugbot](https://cursor.com/bugbot) | Cursor's PR reviewer focused on real bugs, not style | Teams already using Cursor | Paid · usage-based |
| [Graphite](https://graphite.dev) | Stacked pull requests with built-in AI review; acquired by Cursor in December 2025 | Teams shipping many small, stacked PRs | Freemium · Starter $20/user/mo |
| [Qodo](https://www.qodo.ai) | AI code review and test generation across IDE, CLI and Git | Review plus test coverage in one tool | Freemium · Teams $30/user/mo |
| [SonarQube](https://www.sonarsource.com/products/sonarqube/) | Static analysis for quality and security, with AI-assisted fixes | Quality gates in CI, including for AI-written code | Freemium · free community edition |
| [Semgrep](https://semgrep.dev) | Security scanning with an AI assistant that triages findings and cuts noise | Security-minded teams | Freemium |

## 5. Testing and QA

Tools that write, run and maintain tests, from unit-level helpers to full end-to-end QA.

| Tool | What it does | Best for | Pricing |
|---|---|---|---|
| [Playwright](https://playwright.dev) + [Playwright MCP](https://github.com/microsoft/playwright-mcp) | Microsoft's browser testing framework, plus an MCP server that lets agents drive a real browser | Frontend devs pairing a coding agent with real E2E tests | Open source |
| [QA Wolf](https://www.qawolf.com) | AI-built end-to-end tests as Playwright or Appium code you own | Teams that want high coverage without writing it all | Paid · from $50/mo |
| [Momentic](https://momentic.ai) | AI explores your app and turns approved flows into tests stored in your repo | Fast E2E coverage for web apps | Freemium |
| [mabl](https://www.mabl.com) | Low-code platform for web, mobile and API testing | QA teams that prefer a managed platform | Paid · free trial |
| [testRigor](https://testrigor.com) | Tests written in plain English across web, mobile, API and desktop | Non-coders writing and maintaining tests | Paid |
| [Meticulous](https://www.meticulous.ai) | Generates visual end-to-end tests for web frontends automatically | Frontend teams that want regression coverage with no test code | Paid |
| [Applitools](https://applitools.com) | Visual AI checks added to your existing functional tests | Catching UI regressions humans miss | Paid |
| [Percy](https://percy.io) | BrowserStack's visual screenshot testing against approved baselines | Simple visual review in CI | Freemium · 5,000 screenshots/mo free |

## 6. Docs and codebase understanding

Make sense of unfamiliar code, keep docs current, and give agents up-to-date library knowledge.

| Tool | What it does | Best for | Pricing |
|---|---|---|---|
| [DeepWiki](https://deepwiki.com) | Turns any public GitHub repo into a browsable, chat-able wiki | Onboarding to an unfamiliar open source project | Free for public repos |
| [Context7](https://context7.com) | MCP server that feeds current, version-specific library docs to your agent | Stopping agents from using outdated APIs | Free to start |
| [Mintlify](https://www.mintlify.com) | Docs-as-code platform with an AI assistant and AI-friendly output | Public API and developer docs | Freemium · Pro $450/mo |
| [GitBook](https://www.gitbook.com) | Hosted docs with an AI layer and Git sync | Product and internal docs without a build pipeline | Freemium |
| [Swimm](https://swimm.io) | Docs coupled to code that flag what changed on each PR | Keeping internal docs from going stale | Paid · custom |
| [Unblocked](https://getunblocked.com) | Answers engineering questions from code, PRs and chat history | Teams tired of asking "who knows how this works?" | Paid · $29/user/mo, free trial |

## 7. Design-to-code and app builders

From a prompt or a design file to working UI or a full app. Great for prototypes; review the code before production.

| Tool | What it does | Best for | Pricing |
|---|---|---|---|
| [v0](https://v0.app) | Vercel's builder for React and Next.js UI and full-stack apps | Frontend devs who want clean React output | Freemium · $20/mo |
| [Bolt.new](https://bolt.new) | Full-stack apps in the browser, with no local setup | Fast prototypes and demos | Freemium · Pro $25/mo |
| [Lovable](https://lovable.dev) | Polished full-stack apps from chat, with Supabase built in | Founders and designers shipping MVPs | Freemium · Pro $25/mo |
| [Replit](https://replit.com) | Cloud IDE with an AI agent, hosting and databases in one place | Building and deploying without touching infrastructure | Freemium · Core $20/mo + agent usage |
| [Figma Make](https://www.figma.com/make/) | Turns Figma designs and prompts into working, interactive prototypes | Designers and devs working from Figma | Included in Figma plans via AI credits |
| [Builder.io](https://www.builder.io) | Converts Figma designs into code using your own components and design system | Teams with an existing design system | Freemium |

## 8. Model APIs, gateways and SDKs

The building blocks for adding AI to your own products.

| Tool | What it does | Best for | Pricing |
|---|---|---|---|
| [Claude API](https://www.anthropic.com/api) | Anthropic's API for Claude models, with tool use and agent features | Coding, agents and long-context work | Usage-based · per token |
| [OpenAI API](https://platform.openai.com) | OpenAI's API for GPT models, agents, images and audio | The broadest ecosystem of examples and integrations | Usage-based · per token |
| [Gemini API](https://ai.google.dev) | Google's API for Gemini models, tested in Google AI Studio | Multimodal apps, with a free tier for prototyping | Freemium · free tier, then per token |
| [OpenRouter](https://openrouter.ai) | One API and one bill for hundreds of models, with automatic failover | Comparing and switching models without new integrations | Usage-based · provider rates + 5.5% fee on credits |
| [Groq](https://groq.com) | Very low-latency inference on a focused set of open models | Real-time chat and voice features | Freemium · per token |
| [Cerebras](https://www.cerebras.ai) | High-throughput inference with a free daily allowance | Fast prototyping on open models | Freemium · 1M free tokens/day |
| [Together AI](https://www.together.ai) | Wide choice of open-weight models with fine-tuning | Experimenting with and tuning open models | Usage-based · per token |
| [Fireworks AI](https://fireworks.ai) | Production inference and fine-tuning for open models | Shipping open models at scale | Usage-based · per token |
| [Hugging Face](https://huggingface.co) | The hub for open models, datasets and Spaces, plus hosted inference | Finding and trying open models | Freemium · PRO $9/mo |
| [Vercel AI SDK](https://ai-sdk.dev) | TypeScript toolkit for streaming chat, tools and agents across providers | Frontend and full-stack devs building AI features | Open source |

## 9. Running models locally

Keep code and data on your own machine, work offline, or avoid per-token costs.

| Tool | What it does | Best for | Pricing |
|---|---|---|---|
| [Ollama](https://ollama.com) | Pull and run open models with one command; a local API most tools can use | The default way to run models locally | Open source |
| [LM Studio](https://lmstudio.ai) | Desktop app to discover, run and tune local models | A friendly GUI with fine control over hardware | Free · closed source, free for work use |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | The C/C++ engine behind much of local AI, with the widest hardware support | Maximum control and CPU-only machines | Open source |
| [Jan](https://jan.ai) | Open source, offline ChatGPT-style desktop app | Non-terminal users who want privacy | Open source |
| [vLLM](https://vllm.ai) | High-throughput serving engine for multi-GPU Linux setups | Self-hosting models for a team or product | Open source |
| [Open WebUI](https://openwebui.com) | Self-hosted chat interface for local and remote models | A private team chat UI over your own models | Free under 50 users · custom license |

## 10. LLM observability and evals

Once your app calls a model, you need to see what it did, what it cost, and whether it is getting better.

| Tool | What it does | Best for | Pricing |
|---|---|---|---|
| [Langfuse](https://langfuse.com) | Open source tracing, prompt management and evals; now part of ClickHouse | Self-hosting with strict data control | Open source · cloud free tier |
| [LangSmith](https://www.langchain.com/langsmith) | LangChain's platform for tracing, evals and agent deployment | Apps built on LangChain or LangGraph | Freemium |
| [Braintrust](https://www.braintrust.dev) | Eval-first platform with quality gates in CI | Product teams treating prompts like code | Freemium |
| [Helicone](https://www.helicone.ai) | Open source AI gateway with cost tracking, caching and routing | Quick cost visibility across providers | Open source · cloud plans |
| [Arize Phoenix](https://phoenix.arize.com) | Source-available tracing and evaluation, built on OpenTelemetry | Deep evals and debugging of RAG and agents | Free · source-available |

## 11. Everyday AI for research and thinking

General assistants that help with the parts of the job that are not typing code.

| Tool | What it does | Best for | Pricing |
|---|---|---|---|
| [ChatGPT](https://chatgpt.com) | OpenAI's general assistant with search, files and agents | Everyday questions, drafts and debugging help | Freemium |
| [Claude](https://claude.ai) | Anthropic's assistant with projects, artifacts and long documents | Long technical documents, writing and analysis | Freemium |
| [Perplexity](https://www.perplexity.ai) | Answer engine that cites its sources | Researching libraries, errors and changelogs | Freemium |
| [NotebookLM](https://notebooklm.google) | Google's notebook that answers only from the sources you add | Studying specs, RFCs and long docs | Freemium |

---

## What changed in 2026

A few big names moved, merged or retired this year. If a tutorial points you to one of these, here is where things stand.

- **Windsurf is now Devin Desktop.** Cognition folded the Windsurf editor into its Devin product line, and Windsurf pricing now lives on devin.ai.
- **Gemini CLI handed over to Antigravity CLI.** On June 18, 2026, Gemini CLI and the Gemini Code Assist IDE extensions stopped serving free individual users and Google AI Pro and Ultra subscribers, who were moved to Antigravity. Enterprise Code Assist continues for now.
- **Jules is winding down.** Google announced in October 2026 that its async coding agent is being retired, with its features moving into Antigravity.
- **Amazon Q Developer is giving way to Kiro.** AWS set April 30, 2027 as the end of support for the Q Developer IDE plugins and paid subscriptions, and points developers to Kiro.
- **Graphite joined Cursor.** Cursor acquired the stacked-PR and code review tool in December 2025.
- **Pricing moved to credits.** Copilot, Cursor, Kiro, JetBrains AI, Figma and others now meter AI usage with credits on top of a monthly plan, so "unlimited" rarely means unlimited.

---

## How to choose

You do not need every tool. Most developers do well with one agent, one editor, and one or two helpers. A few questions narrow it down fast.

1. **Where do you already work?** If you love your current IDE, add an assistant (Copilot, JetBrains AI, Cline) before switching editors. If you are happy to switch, try an AI-native IDE like Cursor or Kiro for a week.
2. **How much do you want to delegate?** For suggestions and quick edits, an editor assistant is enough. For "do this whole task and show me the diff", use an agent like Claude Code, Codex or Devin.
3. **Can your code leave your machine?** If not, look at Tabnine Enterprise, self-hosted OpenHands or Open WebUI, or local models through Ollama or LM Studio paired with an open source agent like Cline or Aider.
4. **What will it really cost?** Check how the tool meters usage. Credit-based plans can cost far more than the sticker price on heavy days. Open source tools with your own API key give the clearest bill.
5. **Does it fit your stack?** Frontend devs get a lot from v0, Figma Make, Playwright MCP and Context7. Backend and platform teams usually get more from code review bots and agents that can run tests.
6. **Try before you commit.** Nearly everything here has a free tier or trial. Give each candidate the same real task from your backlog and compare the diffs, not the demos.

**A good starter stack for a frontend developer:** Cursor or VS Code with Copilot · Claude Code or Codex for bigger tasks · CodeRabbit on PRs · Playwright with Playwright MCP · Context7 for current docs · v0 or Figma Make for UI ideas.

**A good starter stack on a zero budget:** VS Code with Cline or Kilo Code · Ollama with a strong open model · Antigravity CLI · Playwright · DeepWiki · Percy's free tier.

---

## Contributing

Suggestions and corrections are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. The short version: the tool must be useful to developers, actively maintained, and described honestly.

---

## License

The content of this list is licensed under [CC BY 4.0](LICENSE). You may share and adapt it, including commercially, as long as you give credit and link back.

Tool names and logos belong to their owners. Inclusion is not an endorsement, and nothing here is sponsored.

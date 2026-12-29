# Adam Steen

I build tools that help AI agents follow expert methods in engineering and research. My goal is to make the work easy to check, repeat, and improve.

My background is in quality assurance and hardware repair. When a CAD tool says it cut a hole, I want to know whether the part lost the expected volume, whether the hole is in the right place, and whether the bolt will fit. Each question takes a different check. I build those checks into the tools I give an agent.

I direct development through Claude Code and Codex. I set the requirements, design the system, and decide what evidence would convince me it works. The agents write the code.

## What I’m working on

**Engineering across disciplines.** I’m building a workflow that connects circuit design, simulation, PCB layout, thermal analysis, mechanical fit, and firmware. A change to a power supply’s layout can change its losses. If the new design needs a larger heat sink, the tools should flag the enclosure fit for another check.

**Reproducible research.** I’m building ways to trace a simulation result back to its source data, assumptions, model, and execution environment so someone else can rerun it and challenge the conclusion.

**AI learning and reasoning.** I’m exploring how models can learn new tasks while retaining earlier skills. When I test a new reasoning tool, I give the same AI unfamiliar problems under three conditions — on its own, with structured notes, and with the tool. I keep the budgets comparable and report where the simpler approach ties or wins.

## Selected public projects

| Project | What it does |
| --- | --- |
| [empanel](https://github.com/dreliq9/empanel) and [qa-hard](https://github.com/dreliq9/qa-hard) | Give reviewers the same code independently so one opinion can’t steer the rest. |
| [LLM Intentions](https://github.com/dreliq9/llm-intentions) | Lets Android apps offer tools to AI agents through Android Intents and the Model Context Protocol (MCP). |
| MCP SDKs for [Python](https://github.com/dreliq9/adam-mcp-sdk) and [Zig](https://github.com/dreliq9/adam-mcp-zig) | Give agents a consistent way to validate inputs and handle errors across languages. |
| [archi](https://github.com/dreliq9/archi) | Generates floor plans and checks layouts against residential building rules. |
| [youtube-mcp-v2](https://github.com/dreliq9/youtube-mcp-v2) | Helps researchers trace claims back to transcripts and video frames. |
| [declip](https://github.com/dreliq9/declip) and [fcp-mcp](https://github.com/dreliq9/fcp-mcp) | Turn structured editing instructions into video and support verified edits to Final Cut Pro projects. |

## Working with me

I’m open to consulting on MCP servers, agent infrastructure, and AI-assisted engineering workflows. [Get in touch](mailto:dreliq9@gmail.com).

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/name-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/name-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/name-dark.svg">
  <img src="assets/name-light.svg" width="100%" alt="Priyansh Shah. Distributed systems, AI infrastructure, and the products on top.">
</picture>
</p>

I'm a master's student in computer science at Stony Brook University, graduating in 2028. I work on distributed systems in Go and Rust, infrastructure for AI, and web and mobile products.

[LinkedIn](https://linkedin.com/in/priyanshshah04) · [shah.priyansh04@gmail.com](mailto:shah.priyansh04@gmail.com)

## Project Mesh

[Project Mesh](https://github.com/shahpriyansh04/project-mesh) is a small service mesh in Go that runs apps and AI agents across ordinary laptops, with its own Raft implementation. If a machine dies in the middle of an agent's task, another one continues after the last finished step.

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/handoff-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/handoff-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/handoff-dark.svg">
  <img src="assets/handoff-light.svg" width="100%" alt="Laptop A finishes steps 1 to 3 and stops. Laptop B continues with steps 4 and 5.">
</picture>
</p>

I tested it by killing nodes and cutting connections at random. In 100 runs and 14,984 executions, nothing ran twice.

## Other work

| Project | What it does |
|:--|:--|
| **[Memory-aware inference](https://github.com/shahpriyansh04/memory-aware-rust)**<br>Rust | An LLM serving scheduler that runs short interactive requests next to long jobs within a fixed memory budget. It has an OpenAI-compatible API and works with MLX and llama.cpp. |
| **[FlickMoji](https://github.com/shahpriyansh04/FlickMoji)**<br>Swift | Choose and confirm an emoji on Apple Watch using only the wrist that wears it. The gesture recognizer learns each wearer's movements. |
| **[AdOpt](https://github.com/shahpriyansh04/AdOpt)**<br>Next.js, Express, Gemini | Reads a brand's website and Instagram, then generates ad campaigns and creatives that match its style. |
| **[PashuMitra](https://github.com/shahpriyansh04/PashuMitra)**<br>React, Node.js, Python | A livestock health platform with disease alerts, an AI vet assistant and farm logs. Built by a team of six; I worked mainly on the web app. |
| **[Rubrics](https://github.com/shahpriyansh04/rubrics)**<br>Next.js | Lab grading for colleges, with student import and Word export. |
| **[Scheduler](https://github.com/shahpriyansh04/scheduler)**<br>Next.js | A college timetable that finds free rooms. |

## Tools

**Systems:** Go, Rust, Raft, gRPC<br>
**AI:** LLM serving, agents, RAG, Gemini<br>
**Product:** TypeScript, React, Next.js, Node.js, Python, Swift

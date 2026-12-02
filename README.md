# GitHub Universe 2026 -  Build once, run on any agent

[![Build once, run on any agent — title slide](assets/cover.png)]

**A practical guide to agent skills** · GitHub Universe 2026 · BLD1787B

[Slides (PDF)](slides/talk.pdf) · 


| Speaker | Role |
| --- | --- |
| Diego Cardoso| Senior Solution Engineer, Microsoft |
|

## Summary: 

### Create once, run anywhere  (Diego Cardoso, GitHub Universe 2026)

- Why change: Betting on agents is no longer sustainable once tokens stop being cheap, and agent accuracy then requires real engineering.
- Key concepts: Skills are the packaged "how", a folder with a SKILL.md that loads on demand. Agents are the "who executes": a model, instructions, tools, and a loop. The same skill can serve many agents.
- Best practices: Use the right model for each task, starting with Fusion Standard. Write precise prompts with a goal, scope, constraints, and a definition of done. Keep context and tools lean. Reuse and version skills before creating new ones.
- Spec-driven development and HVE: The spec becomes the contract (Specify → Plan → Tasks → Implement → Converge, using GitHub Spec Kit). Hyper Velocity Engineering uses agents across the whole lifecycle, from backlog to operations, with human review. GitHub Agentic Workflows, now generally available, are safe by default, with minimal permissions, an MCP Gateway, and a firewall. A demo covers Visual Studio, Azure MCP Server, Defender, and SRE Agent.
- Three actions for today: Translate your business into versioned specs. Distribute skills through a single corporate catalog. Reinforce guardrails so tests and policy gates block merges and deployments.

## Demos

- [Task Triage with GitHub Agentic Workflow](https://github.github.com/gh-aw/setup/creating-workflows/)
- [FrontierSquad Copilot](https://microsoft.github.io/frontiersquad-copilot/)
- [Hyper Velocity Engineering](https://github.com/diegodocs/ghaw-hypervelocity-demo)


## License

- [MIT](LICENSE)


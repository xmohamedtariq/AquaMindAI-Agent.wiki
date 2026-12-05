# AquaMind AI Agent

AquaMind helps reverse osmosis (RO) operators and engineers investigate changes in plant performance. Starting with a CSV of sensor readings, it checks data quality, calculates operating indicators, and prepares an incident report explaining what changed, which causes fit the evidence, and what an operator can verify next.

[Try AquaMind AI](https://aquamindai-agent.onrender.com/) · [View the project showcase](https://xmohamedtariq.github.io/AquaMindAI-Agent-Showcase/) · [Watch the introduction](https://youtu.be/lFxuoLklYUI)

## Walk through an investigation

Suppose permeate flow drops during a shift. The operator wants to know whether the readings support a maintenance investigation. A useful first question is:

> When did permeate flow begin to fall? Which other readings changed around the same time, and what should the operator check first?

1. **Check the input.** Review the data validation results before interpreting the apparent drop.
2. **Examine the pattern.** Use the calculated indicators and flagged anomalies to see which measurements changed together.
3. **Review possible causes.** Inspect the engineering references and any relevant past incidents the agent retrieved. Treat each proposed cause as a hypothesis to verify.
4. **Plan the next check.** Use the incident report to choose a verification step. The site team retains control of equipment and operating decisions.

[Follow the demo guide](https://github.com/xmohamedtariq/AquaMindAI-Agent/blob/main/DEMO.md)

## Technical documentation

| If you want to… | Start here |
| --- | --- |
| Understand which tools the agent can use and when an investigation stops | [Agent specification](https://github.com/xmohamedtariq/AquaMindAI-Agent/blob/main/agent_spec.md) |
| Explore the engineering material used during diagnosis | [Knowledge collection](https://github.com/xmohamedtariq/AquaMindAI-Agent/tree/main/knowledge) |
| Follow a recorded investigation step by step | [Execution traces](https://github.com/xmohamedtariq/AquaMindAI-Agent/tree/main/traces) |
| Review how project capabilities were verified | [Verification evidence](https://github.com/xmohamedtariq/AquaMindAI-Agent/tree/main/evidence) |
| Understand model usage and per-task costs | [Cost analysis](https://github.com/xmohamedtariq/AquaMindAI-Agent/blob/main/cost_analysis.md) |
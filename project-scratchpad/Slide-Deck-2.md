# Tool Taxonomy

---

## Tool Hierarchy

Visual diagram showing the four tool types arranged by complexity and use case:

```mermaid
flowchart TB

commands["Slash Commands"] --> skills["Skills"] --> agents["Agents"] --> mcp["MCP Servers"]
```

---

### Slash Commands: The Frequent Flyer

Explain slash commands as parameterised shortcuts for repetitive tasks. Show example of `/todo` command with clear before/after comparison. When to use: daily actions with variable inputs.

---

### Skills: The Orchestrator

Display skill structure showing multi-step workflow coordination. Explain these handle complex operations you'd otherwise have to manually sequence. When to use: anything needing multiple tool calls.

---

### Agents: The Delegator

Conceptual explanation of autonomous task completion - you set goals, the agent figures out steps. When to use: work you can fully hand off. Keep this brief, it's not the focus today.

---

### MCP Servers: The Bridge Builder

Show how MCP servers connect Claude to external systems and tools. Quick example of an existing server in action. When to use: integrating with services beyond Claude's native capabilities.

---

## Tool Economics

---

### The Hidden Cost: Context Windows

Stark visual showing context window as finite resource, with bars showing how much different tools consume. Introduce the concept that every tool has an overhead cost before it does any work.

---

### Token Economics: The Reality Check

Live pricing breakdown showing daily/monthly costs at different usage levels. Include the "convenience tax" calculation - what does having 5 MCP servers running constantly actually cost you?

---

### Context Consumption Demo: Adding Tools

Before/after comparison showing context window usage as tools are added. Start with baseline, add one MCP server, add another, add skill, show after 10 messages. Visual representation of context bloat.

---

### Performance Degradation Points

Chart showing response time and quality degradation as context fills. The practical threshold where things start feeling sluggish isn't the theoretical limit.

---

## Design Principle: Efficiency Through Constraint

Core message that good tool design means being selective about what runs when. Not every tool needs to be active all the time. Constraint drives better solutions.

---

### Choosing Your Tool Type

Decision tree or matrix helping participants map their friction point to the right tool type. Based on frequency, complexity, and context requirements.

---

### Building Phase: What Success Looks Like

Set expectations for the practical build session: working prototype over production code, solve one problem well rather than many problems poorly, iteration beats perfection.
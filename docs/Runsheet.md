# Facilitator Runsheet

## Section 1: The Friction Audit (10:00-10:40) - 40 mins

### Activity Launch (10:00-10:05)

**Actions:**
1. Distribute/offer audit templates
2. Set 15-minute timer visibly
3. Emphasise honesty over politeness

### Individual Work Phase (10:05-10:20)

**Facilitator Tasks:**
- Circulate quietly, observe common themes
- Offer prompts to stuck participants:
  - "What did you have to Google last week?"
  - "What task do you always procrastinate?"
  - "When do you open a terminal instead of using the IDE?"
- Note patterns for later callback
- Maintain timer visibility

**Common Issues:**
- **"Everything works fine"** - Probe with: "What takes you 5 steps that should take 1?"
- **Too many items** - Focus them: "Top three that happen daily"
- **Too abstract** - Push for specifics: "Show me exactly what you do"

### Teaching Segment (10:20-10:30)

**Key Points to Cover:**
1. **Friction-driven development** (5 min)
   - Friction as a design signal
   - The economics of personalisation vs suffering
   - Introduction to the tool hierarchy we'll explore

**Demonstration:**
Show your own friction audit - be honest about your own pain points

**Engagement Technique:**
Ask for show of hands: "Who has a friction point they think is too weird to admit?" Then share your weirdest one.

### Output Consolidation (10:30-10:40)

**Actions:**
1. Guide participants to identify top 3 friction points
2. Have them rank by frequency × impact
3. Select ONE for immediate focus

**Transition Check:**
Ensure everyone has their target friction point identified before moving on

---

## Section 2: Tool Taxonomy & Context Economics (10:40-11:45) - 1 hr 5 mins

### Teaching Block (10:40-11:00)

#### Claude Code Tool Taxonomy (10:40-10:50)
- **Slash Commands:** For frequent, parameterised tasks
	- Demo: Create simple `/todo` command
	- When to use: Repetitive actions with variable inputs
- **Skills:** For complex, multi-step workflows
	- Show skill structure but don't build (time constraint)
	- When to use: Orchestrating multiple operations
- **Agents:** For autonomous task completion
	- Conceptual explanation only
	- When to use: Delegatable cognitive work
- **MCP Servers:** For system integration
	- Quick demo of existing server
	- When to use: Bridging external tools

#### The Hidden Costs (10:50-11:00)
**Visual Aid:** Live token counter if possible

**Key Points:**
1. **Every tool has a context cost**
	- MCP servers: 500-2000 tokens just to exist
	- Skills: 100-500 tokens per skill
	- System prompts: Often hidden consumers
2. **Context window as finite resource**
	- Current limits and practical limits
	- The rule (stay under the threshold for responsiveness)
3. **Token economics**
	- Show actual pricing calculator
	- Daily/monthly cost projections
	- The "convenience tax" of always-on tools

**Demonstration:**
Live context profiling - add tools one by one, watch context grow

### Live Profiling Demo (11:00-11:15)
**Setup:**
1. Start with clean Claude Code instance
2. Have participants follow along if possible

**Demonstration Flow:**
1. Baseline measurement (empty context)
2. Add single MCP server - measure
3. Add second server - measure
4. Add custom skill - measure
5. Show conversation after 10 messages
6. Demonstrate context overflow symptoms

**Key Observations to Highlight:**
- Rate of context consumption
- Performance degradation points
- Cost implications at scale

### Practical Build Session (11:15-11:45)

#### Setup Phase (11:15-11:20)
**Actions:**
1. Ensure everyone has chosen tool type for their friction point
2. Provide boilerplate code on screen/handout
3. Remind about documentation resources
4. Set expectation: "Working prototype, not production code"

#### Active Building (11:20-11:45)
**Common Blocks and Solutions:**
- **Syntax Errors:**
	- Have syntax reference sheet ready
	- Encourage using Claude itself for debugging
- **Scope Creep:**
	- "Minimum viable solution first"
	- "Park that feature for version 2"
- **Environment Issues:**
	- Have backup: "Here's a working example, modify it"
	- Pair with neighbour if totally blocked

---

## Section 3: Collaborative Toolmaking (11:45-13:00) 1 hr 15 mins

### Setup & Instruction (11:45-11:55)

Explain the activity

### Group Build Session (11:55-12:45)

#### Project Selection (11:55-12:10)
**Process:**
1. Rapid brainstorm of shared friction points (2 min)
2. Dot voting on most compelling (1 min)
3. Quick feasibility check (1 min)
4. Commit to choice (1 min)

**Backup Project:**
If group can't decide, have backup ready:
"Team notification system that respects different communication preferences"

#### Architecture Phase (12:10-12:25)
**Facilitate:**
1. Identify core requirements
2. List different approach preferences
3. Find overlap zones
4. Assign component ownership

**Key Message:**
"The compromises ARE the learning"

#### Build Phase (12:25-12:45)

**Structure Options:**
- **Mob programming:** One driver, everyone navigates
- **Parallel build:** Components built separately
- **Pair and share:** Pairs tackle different aspects

**Facilitator Role:**
- Keep momentum over perfection
- Document decisions on board
- Prevent single person domination
- Celebrate clever compromises

### Reflection and Close (12:55-13:00)

1. **Discovery Sharing** (3 min)
	 - "Three surprising things about others' workflows"
	 - Rapid fire, no discussion
2. **Idea Theft Declaration** (1 min)
	 - "What are you definitely stealing?"
	 - Celebration of productive theft
3. **Close** (1 min)
	 - Next steps reminder
	 - Community resources
	 - Thank you and dismissal

---

## Post-Session Checklist

### Immediate (First 10 minutes)
- [ ] Save all demonstration code to repository
- [ ] Export chat histories if valuable
- [ ] Note any technical issues for next time
- [ ] Quick participant feedback while leaving
- [ ] Document any brilliant participant solutions

### Same Day
- [ ] Send follow-up email with resources
- [ ] Upload code examples to shared repository
- [ ] Create/update FAQ based on questions
- [ ] Log attendance and completion rates
- [ ] Reflect on energy management

### Within 48 Hours
- [ ] Process formal feedback forms
- [ ] Schedule office hours if promised
- [ ] Update materials based on session learning
- [ ] Share highlights with stakeholders
- [ ] Plan improvements for next delivery

---

## Emergency Protocols

### Complete Technical Failure
1. Switch to whiteboard architecture session
2. Focus on design patterns over implementation
3. Use paper prototyping for tool design
4. Emphasise peer learning and discussion

### Participant Crisis
1. Offer break and private discussion
2. Provide alternative activity
3. Enable graceful exit if needed
4. Follow institutional safeguarding procedures

### Time Overrun
**Priority Order for Cutting:**
1. Trim down Project Selection time
2. Skip live debugging demo
3. Shorten group build
4. Never skip: Friction audit, personal build attempt, reflection

---

## Additional Resources

### Code Templates
Available in `/templates` directory:
- Basic slash command
- Simple MCP server
- Context monitoring script
- Debugging checklist

### Documentation Links
Keep these ready:
- Claude Code official docs
- MCP specification
- Community examples repository
- Token pricing calculator

### Backup Slides
Minimal deck includes:
- Tool taxonomy diagram
- Context economics visualisation
- Architecture patterns
- Contact/community information

---

*Remember: This runsheet is a guide, not a script. Respond to the room's needs, trust your expertise, and enable participants to build tools as unique as they are.*
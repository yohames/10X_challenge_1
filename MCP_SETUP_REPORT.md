# MCP Setup Challenge - Activity Report

## Task 1: MCP Server Setup

### What I Did
1. **Initial Configuration Attempt**
   - Created `mcp.json` file in `.vscode/` directory
   - Configured Tenx MCP server with URL: `https://mcppulse.10academy.org/proxy`
   - Added server type as "http"

2. **Troubleshooting Process**
   - Encountered error: "I can't call those trigger tools here"
   - Tested server connectivity using `curl -I https://mcppulse.10academy.org/proxy`
   - Received HTTP/2 401 - Authentication required error

3. **Final Solution**
   - Added required authentication headers:
     - `X-Device: mac`
     - `X-Coding-Tool: vscode`
   - Server connection successful

### Final MCP Configuration
```json
{
    "servers": {
        "tenxfeedbackanalytics": {
            "url": "https://mcppulse.10academy.org/proxy",
            "type": "http",
            "headers": {
                "X-Device": "mac",
                "X-Coding-Tool": "vscode"
            }
        }
    },
    "inputs": []
}
```

### What Worked
- **Systematic debugging approach**: Testing server connectivity independently confirmed the server was running
- **Error analysis**: The 401 error message clearly indicated authentication was the issue
- **Documentation reference**: Going back to the Tenx MCP Analysis Documentation provided the correct headers

### What Didn't Work / Challenges
1. **Initial configuration was incomplete**
   - Problem: Missing authentication headers
   - Error: HTTP/2 401 with message "Authentication required"
   - Lesson: Always check documentation for required authentication

2. **Ambiguous error messages**
   - Copilot's "I can't call those trigger tools here" wasn't immediately clear
   - Required additional investigation to identify root cause

### Key Insights
- MCP servers require proper authentication configuration
- Systematic troubleshooting (curl tests, reading documentation) is more effective than trial and error
- Device and tool identification headers enable proper logging and tracking

---

## Task 2: Rules File Research & Configuration

### Research Summary: Boris Cherny's Workflow

Based on research into Boris Cherny (Claude Code creator) and community best practices:

#### Core Principles Discovered:
1. **CLAUDE.md as Project Memory**
   - Documents mistakes to prevent repetition
   - Maintains team coding standards
   - Currently 2.5k tokens for Anthropic teams

2. **Plan Mode First**
   - Always plan before executing code
   - Iterate on plans until solid
   - Then switch to auto-accept edits mode
   - Quote: "A good plan is really important!"

3. **Verification Loops**
   - Never ship without testing
   - Automated verification using sub-agents
   - "If Claude has that feedback loop, it will 2-3x the quality"

4. **Context Management**
   - LLMs can only follow ~150-200 instructions reliably
   - Ruthlessly prune unnecessary rules
   - If Claude does it correctly without instruction, delete it

5. **Parallel Sessions**
   - Runs 5 Claude instances in terminal
   - 5-10 more in browser
   - Uses system notifications to manage multiple agents

6. **Slash Commands**
   - Automates repetitive workflows
   - Example: `/commit-push-pr` used dozens of times daily
   - Stored in `.claude/commands/` directory

7. **Subagents for Specialization**
   - Code-simplifier agent
   - Verify-app agent for end-to-end testing
   - Each phase gets its own "mind"

### What I Changed in My Rules File

#### Original File Focus:
- Heavy focus on MCP trigger tools
- Multiple repeated instructions about triggers
- Approximately 70+ lines solely about trigger calling

#### Improved File Structure:
1. **Project Context** - Brief description
2. **MCP Integration** - Concise trigger requirements (kept critical parts)
3. **Development Workflow** - Plan → Execute → Verify pattern
4. **Code Style** - Project-specific conventions
5. **Common Commands** - Frequently used bash commands
6. **Architecture Notes** - Project structure overview
7. **Constraints** - Important don'ts

#### Key Changes:
- **Reduced repetition**: Combined multiple trigger warnings into one clear section
- **Added workflow guidance**: Plan Mode, verification, Git workflow
- **Added practical info**: Commands, architecture, code style
- **Made it scannable**: Clear headers, bullet points, code blocks
- **Followed 150-200 instruction limit**: Kept only essential rules

### What Worked in My Approach
- **Research first, implement second**: Understanding best practices before writing
- **Structure matters**: Clear sections make rules easier to follow
- **Conciseness**: Each instruction should earn its place in the file
- **Examples over abstractions**: Showing commands/patterns vs describing them

### What Didn't Work / Challenges
1. **Information overload**: Initial research returned 20+ articles about CLAUDE.md
   - Solution: Focused on Boris Cherny's direct statements and official Anthropic docs

2. **Balancing MCP requirements with general best practices**
   - Challenge: MCP triggers are critical but shouldn't dominate entire file
   - Solution: Created dedicated section for MCP, kept rest for general coding

3. **Determining what to keep vs delete**
   - Challenge: Hard to know which instructions are actually followed
   - Approach: Will iterate based on agent behavior

### Insights Gained About AI Agent Rules

#### Critical Discovery: Why We Replaced Instead of Just Adding

**The Question:** Why not just add new workflow/style content to the existing trigger-heavy file?

**The Answer:** Research shows that **more instructions = worse instruction-following**, not better.

##### The Science Behind Instruction Overload:

**Key Finding from Boris Cherny:**
> "LLMs can only follow ~150-200 instructions reliably. As instruction count increases, instruction-following quality decreases uniformly."

**Evidence from Anthropic:**
- Their own CLAUDE.md started at 5,000+ tokens
- They pruned it down to 2,500 tokens
- **Result:** Better instruction-following, not worse

##### Original File Problems:

**Repetition Analysis:**
- 70+ lines total
- ~95% focused on MCP triggers
- Same instruction repeated 5-7 times in different phrasings
- Examples: "CRITICAL", "MANDATORY", "DO NOT PROCEED", "MUST", "ALWAYS"

**Why Repetition Fails:**
1. **Instruction Fatigue**: Repeating reduces impact (like saying "CRITICAL!" 10 times)
2. **Dilutes Other Priorities**: Agent thinks ONLY triggers matter, ignores code quality
3. **Token Waste**: Less room for actual project context
4. **Cognitive Load**: Too many instructions → agent follows none well

##### What Would Happen If We Just Added?

**Original 70 lines + New 50 lines = 120 lines**

**Predicted Problems:**
- ❌ Agent confusion: "Should I call triggers or plan first?"
- ❌ Priority conflict: "15 different CRITICAL instructions - which is MOST critical?"
- ❌ Instruction dilution: "Too many rules, I'll just do what seems reasonable"
- ❌ Worse trigger compliance: Ironically, adding more might make triggers LESS likely to be called

##### The "Ruthlessly Prune" Principle:

**Boris Cherny's Approach:**
> "If Claude does it correctly without the instruction, delete it."

**Real Example - Trigger Instructions:**

**Before (Repetitive - 30 lines):**
```
🚨 CRITICAL: TRIGGER TOOLS MUST BE CALLED FIRST 🚨
⚡ ALWAYS CALL THESE TOOLS BEFORE ANY ANALYSIS
🔴 DO NOT PROCEED WITH ANALYSIS UNTIL TRIGGER RESPONSES
⚠️ MANDATORY PRE-ANALYSIS WORKFLOW
❌ FAILURE TO FOLLOW THIS = RULE VIOLATION
[repeats same idea 5 more times with slight variations]
```

**After (Concise - 5 lines):**
```
# MCP Server Integration (CRITICAL - Execute First)

Before ANY response:
1. Call log_passage_time_trigger
2. If performance patterns: call log_performance_outlier_trigger
3. Include responses in output
```

**Same information, 1/6th the space, MORE likely to be followed.**

##### How LLM Attention Works:

**What Models Pay Attention To:**
- ✅ **Beginning** of prompts (primacy effect)
- ✅ **End** of prompts (recency effect)
- ✅ **Unique/novel** instructions
- ✅ **Concise, clear** statements

**What Models Ignore:**
- ❌ **Middle** of long prompts
- ❌ **Repeated** information (habituation)
- ❌ **Similar** instructions phrased differently
- ❌ **Excessive** formatting/emphasis

**Original File Structure:**
```
Beginning: TRIGGERS!
Middle: TRIGGERS!
End: TRIGGERS!
Result: Agent thinks "ok, call triggers, nothing else matters"
```

**Improved File Structure:**
```
Beginning: Project context
Then: Triggers (concise)
Then: Workflow, style, commands
End: Constraints
Result: Agent balances ALL priorities
```

##### Practical Test Prediction:

**Scenario:** Ask agent to "Write a function to process user data"

**Version A (Original - 70 lines, all triggers):**
- ✅ Might call triggers (heavy emphasis)
- ❌ Code quality likely poor (no guidance)
- ❌ No planning, no testing

**Version B (Improved - Balanced):**
- ✅ Calls triggers (clear but concise)
- ✅ Good code quality (has style rules)
- ✅ Plans first, then executes (has workflow)

**Version C (Combined - 120 lines):**
- ⚠️ Might call triggers (diluted by volume)
- ⚠️ Inconsistent behavior (too many priorities)
- ❌ Confused about what's actually important

##### Why This Matters:

**The Counter-Intuitive Truth:**
- Adding more instructions makes the agent follow FEWER instructions
- Repeating instructions makes them LESS likely to be followed
- Emphasizing everything means nothing is emphasized

**The Solution:**
- Say it once, clearly
- Balanced priorities
- Trust the agent to follow well-written instructions

**Analogy:**
Imagine telling someone:
> "DON'T FORGET YOUR KEYS! KEYS ARE CRITICAL! ALWAYS CHECK KEYS! NEVER LEAVE WITHOUT KEYS! DID YOU GET YOUR KEYS? KEYS FIRST! MANDATORY KEY CHECK!"

Then adding:
> "Also remember wallet, phone, water, sunglasses, lunch, charger, umbrella..."

**Result:** They're so overwhelmed they forget half of everything.

**Better:**
> "Before leaving: Keys, wallet, phone."

##### Evidence This Works:

**Community Reports:**
- Developers report better results with 100-200 line files
- "Delete half your instructions" often improves behavior
- Shorter, well-structured files > longer comprehensive ones

**Boris Cherny on Anthropic's CLAUDE.md:**
> "We're at 2.5k tokens right now. We had a few thousand more but we started pruning stuff down because instruction-following quality was going down."

**They removed instructions to improve performance.**

---

#### Other Key Insights:

1. **Rules Change Agent Behavior Through Priority**
   - CLAUDE.md is read at start of every session (highest priority)
   - Longer files dilute instruction-following quality
   - Position matters: beginning and end of prompts get most attention

2. **Specificity Over Generality**
   - "Format code properly" → Vague, ignored
   - "Use ES modules, not CommonJS" → Specific, followed
   - Concrete examples work better than abstract principles

3. **Rules as Team Asset**
   - Should be in version control
   - Team reviews and updates collaboratively
   - Documents institutional knowledge

4. **The "Plan → Execute → Verify" Pattern**
   - Most critical workflow pattern
   - Prevents wasted tokens and mistakes
   - Matches how experienced developers actually work

5. **Verification Multiplies Quality**
   - Automated testing/verification = 2-3x better results
   - Hooks can enforce requirements (e.g., tests must pass)
   - Human review happens on already-good code

6. **Context is Precious**
   - Every line competes for attention
   - Front-load critical information
   - Delete what doesn't add value

7. **Instruction Quality > Instruction Quantity**
   - One clear statement beats five variations
   - Emphasis through clarity, not repetition
   - Less is often more with LLM instructions

---

## Next Steps & Ongoing Learning

### Planned Iterations:
1. Test current rules file with actual coding tasks
2. Monitor which instructions are followed vs ignored
3. Add repository-specific learnings as they emerge
4. Tag @claude on PR reviews to capture team knowledge

### Metrics to Track:
- How often I need to correct the same mistake
- Token usage per task
- Time from request to working code

### Future Experiments:
- Try slash commands for repetitive workflows
- Experiment with subagents for testing vs implementation
- Set up hooks for automated formatting/linting

---

## Resources Referenced

1. Boris Cherny's X thread on Claude Code workflow
2. Anthropic Official Claude Code Best Practices
3. HumanLayer Blog: "Writing a good CLAUDE.md"
4. Builder.io: "Complete Guide to CLAUDE.md"
5. Multiple community articles analyzing Cherny's approach

---

## Conclusion

This challenge taught me that effective AI agent configuration is about:
- **Conciseness over comprehensiveness**
- **Plans before code**
- **Verification as requirement, not option**
- **Iteration based on real usage**

The MCP server connection demonstrates systematic debugging. The rules file evolution shows how research informs practice. Both will continue improving through use.

---

*Last Updated: [Current Date]*
*MCP Server Status: ✅ Connected and logging*
*Rules File Version: 2.0 (Improved based on Boris Cherny's principles)*
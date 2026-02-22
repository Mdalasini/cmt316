# Chapter 5: Evaluation Methods

## The Uncomfortable Truth

You are not the user. Neither is your product manager, your CEO, or that vocal customer who emails suggestions daily. Good intentions don't guarantee usable design. Neither does following guidelines, copying competitors, or trusting your instincts.

Evaluation is where assumptions meet reality. It's where you discover that the feature you thought was brilliant confuses everyone, that your "intuitive" navigation requires a manual, that your accessibility efforts fell short.

Evaluation isn't optional. It's the difference between design and decoration.

---

## Nielsen's 10 Usability Heuristics: The Expert's Lens

Jakob Nielsen's heuristics remain the gold standard for expert evaluation. They work because they're memorable, applicable, and grounded in decades of research.

### 1. Visibility of System Status

Users must know what's happening. Immediately.

- **Good**: Progress bars, loading spinners with time estimates, "Saved" confirmations
- **Bad**: Frozen screens, silent failures, mysterious delays
- **Principle**: Feedback within reasonable time (typically <1 second for direct manipulation)

### 2. Match Between System and the Real World

Speak human. Not engineer.

- **Good**: "Delete this file?" in familiar terms
- **Bad**: "Terminate process ID 4729?"
- **Principle**: Follow real-world conventions; information appears in natural, logical order

### 3. User Control and Freedom

Mistakes happen. Make them recoverable.

- **Good**: Undo/redo, breadcrumbs, clear exits from modal states
- **Bad**: Irreversible actions without confirmation, dead-end flows
- **Principle**: Emergency exits clearly marked; undo as default expectation

### 4. Consistency and Standards

Don't reinvent. Leverage learned conventions.

- **Good**: Search icon (magnifying glass), hamburger menu for navigation
- **Bad**: Custom gestures without onboarding, icons that contradict platform standards
- **Principle**: Platform conventions exist because users know them

### 5. Error Prevention

Better than good error messages: no errors at all.

- **Good**: Auto-formatting phone numbers, disabled submit until validation passes, constraints
- **Bad**: Allowing invalid inputs, then scolding users with error messages
- **Principle**: Design that eliminates error-prone conditions or checks for them

### 6. Recognition Rather Than Recall

Minimize memory burden. Make options visible.

- **Good**: Dropdown menus, recently used items, inline help
- **Bad**: Hidden commands, requiring memorized shortcuts without alternatives
- **Principle**: Instructions should be visible or easily retrievable

### 7. Flexibility and Efficiency of Use

Novices and experts share the same interface.

- **Good**: Keyboard shortcuts, customizable workspaces, accelerators
- **Bad**: One-size-fits-all that frustrates both groups
- **Principle**: Shortcuts invisible to novices, available to experts

### 8. Aesthetic and Minimalist Design

Every element competes for attention. Make them earn it.

- **Good**: White space, clear hierarchy, essential information only
- **Bad**: Cluttered dashboards, irrelevant information in error messages
- **Principle**: Dialogues shouldn't contain info that's rarely needed

### 9. Help Users Recognize, Diagnose, and Recover from Errors

When errors happen—and they will—make them useful.

- **Good**: "That email address doesn't look right. Did you mean...@gmail.com?"
- **Bad**: "Error 0x80070057"
- **Principle**: Plain language, precise problem description, constructive solution

### 10. Help and Documentation

The best systems don't need documentation. The next best have excellent documentation.

- **Good**: Contextual help, searchable docs, task-oriented guides
- **Bad**: PDF manuals, help that opens in new windows, generic FAQs
- **Principle**: Easy to search, focused on user's task, concrete steps

---

## Formative vs. Summative Evaluation

These aren't synonyms. They're fundamentally different activities at different stages.

### Formative Evaluation: Shaping the Design

**When**: During design, before finalization
**Goal**: Identify problems and fix them
**Methods**: Heuristic evaluation, cognitive walkthroughs, informal user testing
**Questions**: What confuses users? Where do they get stuck? What's missing?

**The mindset**: We're learning. Everything is provisional.

### Summative Evaluation: Judging the Outcome

**When**: After implementation, or for competitive comparison
**Goal**: Measure against benchmarks or competitors
**Methods**: Controlled usability studies, A/B testing, metrics analysis
**Questions**: Did we meet our goals? How do we compare? Is it good enough?

**The mindset**: We're validating. Results determine next steps.

**Critical distinction**: Formative finds problems to fix. Summative measures success.

---

## Heuristic Evaluation: The Expert Review

### The Method

1. **Recruit evaluators** – 3-5 experts familiar with heuristics and domain
2. **Brief independently** – Each evaluator reviews alone first
3. **Inspect systematically** – Against heuristics, one at a time
4. **Aggregate findings** – Group session to discuss and prioritize
5. **Report** – Severity ratings, recommendations, rationale

### Severity Ratings

| Rating | Description | Action |
|--------|-------------|--------|
| **4 - Catastrophic** | Blocks task completion, irreversible data loss | Fix immediately |
| **3 - Major** | Significant frustration, workaround required | Fix before release |
| **2 - Minor** | Annoyance, easily worked around | Fix if time permits |
| **1 - Cosmetic** | Polishing, inconsistency | Fix in future release |
| **0 - Not a problem** | Not actually an issue | Document why |

### Why It Works

- **Cheap**: No users to recruit, no lab to book
- **Fast**: Can be done in hours, not days
- **Comprehensive**: Experts spot issues novices miss
- **Actionable**: Specific violations with clear fixes

### Limitations

- **Expert bias**: Different evaluators find different problems
- **False positives**: Not every violation is a real user problem
- **Can't replace users**: Experts aren't users; validation testing still required

---

## Usability Testing: Watching Real Humans

### The Components

**Participants**
- Representative of actual user population
- 5 participants catch ~85% of problems (Nielsen's law)
- More participants find diminishing returns; better to test iteratively

**Tasks**
- Realistic scenarios, not feature demonstrations
- Specific but not scripted: "Book a flight to Paris" not "Click the Flights tab"
- Cover critical paths and edge cases

**Metrics**
- **Effectiveness**: Task completion rate, errors made
- **Efficiency**: Time on task, clicks/actions required
- **Satisfaction**: Post-task questionnaires (SEQ), post-test (SUS, NPS)

### The Testing Session

1. **Welcome & consent** – Explain thinking-aloud protocol
2. **Pre-test questionnaire** – Context, experience level
3. **Tasks** – Observer silent; participant narrates thoughts
4. **Post-task questions** – Difficulty rating, what was confusing
5. **Debrief** – Discuss overall experience, suggestions

### Thinking Aloud Protocol

Participants verbalize their thoughts as they work. Not事后解释—real-time stream of consciousness.

**Prompts when silent**: "What are you thinking?" "What would you do next?"

**What you learn**:
- Misconceptions about how the system works
- Where they hesitate or struggle
- Emotional reactions (frustration, delight, confusion)

### Remote vs. In-Person

| Aspect | In-Person | Remote |
|--------|-----------|--------|
| Setup | Lab, equipment, scheduling | Software, screen sharing |
| Observation | Body language, eye tracking | Limited to screen/audio |
| Reach | Local participants only | Global, diverse |
| Cost | Higher (space, travel) | Lower, but tooling costs |
| Naturalism | Artificial environment | User's own context |

---

## Other Evaluation Methods

### Cognitive Walkthrough

Step through tasks from a user's perspective:
1. Will the user try to achieve the right action?
2. Will they notice the correct control?
3. Will they associate the control with the desired action?
4. After acting, will they see progress toward their goal?

**Best for**: Early design, understanding learnability

### A/B Testing

Compare two versions with real users in production.

**Best for**: Optimizing known paths, settling design debates with data
**Risk**: Tells you what works, not why; optimizes local maxima

### Analytics and Telemetry

Aggregate behavioral data: click paths, drop-off points, feature usage.

**Best for**: Understanding scale of problems, identifying where to investigate
**Limitation**: Shows what happens, not why; no emotional or cognitive data

---

## Key Takeaways

- Nielsen's 10 heuristics provide a structured framework for expert evaluation
- Formative evaluation shapes design during development; summative evaluation judges final outcomes
- Heuristic evaluation is fast, cheap, and comprehensive but can't fully replace user testing
- Usability testing with 5 participants finds most problems; iterative testing beats large samples
- Thinking-aloud protocol reveals cognitive processes invisible to observation alone
- Multiple evaluation methods (expert review, user testing, analytics) provide complementary insights

---

## Memory Anchors

- **"You are not the user"**
- **Heuristics: Visibility, Match, Control, Consistency, Prevention, Recognition, Flexibility, Minimalism, Error Recovery, Help**
- **Formative = shape; Summative = judge**
- **5 users catch 85% of problems—iterative beats massive**
- **Thinking aloud reveals invisible cognitive processes**

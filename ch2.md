# Chapter 2: Human Factors and Cognitive Psychology

## The Brain as Interface

Every interface you design collides with a three-pound organ that evolved to track prey across savannas, not to parse nested menu hierarchies. Understanding how human memory, attention, and cognition actually work isn't academic trivia—it's the foundation of every good design decision you'll make.

Users aren't broken. Your interface is asking them to work against millions of years of evolutionary wiring.

---

## Memory: The Leaky Bucket

Human memory isn't a hard drive. It's more like a leaky bucket with multiple compartments, each with different properties.

### Short-Term Memory (Working Memory)

- **Capacity**: Approximately 4±1 chunks of information (not the famous 7±2—that was for memorization, not simultaneous processing)
- **Duration**: 15-30 seconds without rehearsal
- **Function**: Active processing, manipulation, problem-solving

**Design Implication**: Don't make users hold information in working memory while navigating your interface. If they need to compare data across screens, they're already failing. Display relevant information where it's needed.

### Long-Term Memory

- **Capacity**: Essentially unlimited
- **Duration**: Potentially permanent
- **Types**: 
  - *Explicit (Declarative)*: Facts, events, concepts
  - *Implicit (Procedural)*: Skills, habits, conditioned responses

**Design Implication**: Interfaces should feel familiar. Users draw on procedural memory—expecting search boxes in the top-right, navigation on the left, confirmation dialogs before destructive actions. Violate these patterns and you force explicit cognitive processing, which is slower and more error-prone.

### Recognition vs. Recall

This distinction separates good interfaces from frustrating ones:

| Recognition | Recall |
|-------------|--------|
| Seeing options and selecting | Generating information from memory |
| Low cognitive load | High cognitive load |
| Menus, icons, dropdowns | Command lines, blank search fields |
| Example: Choosing a font from a list | Example: Remembering the exact font name |

**Golden Rule**: Prefer recognition over recall. Always.

---

## Attention: The Scarcest Resource

Attention is zero-sum. Focusing on one thing means ignoring others. And humans are terrible at multitasking—we're just rapidly switching attention, poorly.

### Selective Attention

We filter. The cocktail party effect proves it: in a noisy room, you can focus on one conversation while filtering out others—until someone says your name. Your interface competes for attention in an environment saturated with notifications, alerts, and distractions.

### Inattentional Blindness

Users literally won't see things they're not looking for. The famous "invisible gorilla" experiment: viewers counting basketball passes completely miss a person in a gorilla suit walking through the scene. 

**Design Implication**: Important information must interrupt the right attention channel. A subtle color change might be invisible to a user focused on a different task area.

### Cognitive Load Theory

Cognitive load comes in three flavors:

1. **Intrinsic Load** – The inherent complexity of the task itself. Can't be reduced, only managed.
2. **Extraneous Load** – Unnecessary complexity added by poor design. This is your fault.
3. **Germane Load** – Productive effort that leads to learning and schema construction.

**Your job**: Maximize germane load, minimize extraneous load, manage intrinsic load through scaffolding and progressive disclosure.

---

## User-Centered Design: Personas as Compass

Personas aren't demographic profiles. They're behavioral archetypes that help teams maintain user focus.

### What Makes a Good Persona?

- **Grounded in research** – Not invented in a conference room
- **Specific** – "Maria, 34, accountant" beats "The User"
- **Goal-oriented** – What is Maria trying to accomplish?
- **Pain-point aware** – What frustrates her about current solutions?
- **Contextual** – Where, when, and how does she interact?

### The Anti-Pattern: The Elastic User

Beware the "elastic user"—a shape-shifting entity that conveniently supports whatever argument the designer wants to make. "Users will love this feature!" Which users? All of them? How do you know?

Personas force specificity. When someone says "the user wants X," the response is: "Which persona? Maria or David? They want different things."

---

## Hierarchical Task Analysis (HTA)

HTA breaks complex activities into manageable chunks. It's decomposition with purpose.

### The Structure

```
Goal: Book a flight
├── Plan 0: Search → Select → Pay
│   ├── Task 1.0: Enter search criteria
│   │   └── Sub-task 1.1: Select dates
│   │   └── Sub-task 1.2: Choose destinations
│   ├── Task 2.0: Review search results
│   │   └── Sub-task 2.1: Filter by price
│   │   └── Sub-task 2.2: Compare flight times
│   └── Task 3.0: Complete purchase
│       └── Sub-task 3.1: Enter passenger details
│       └── Sub-task 3.2: Process payment
```

### Plans

Plans specify the order of subtasks:
- **Fixed sequence**: Do 1, then 2, then 3
- **Optional**: Do 1, optionally 2, then 3
- **Selection**: Do 1 or 2 or 3
- **Iteration**: Keep doing 1 until condition X

**When to Use HTA**:
- Understanding complex workflows
- Identifying efficiency improvements
- Designing training materials
- Evaluating where users might struggle

---

## Cognitive Biases in Interface Design

Users don't behave rationally. They behave predictably irrationally. Key biases to know:

| Bias | Description | Design Response |
|------|-------------|-----------------|
| **Hick's Law** | Decision time increases with more options | Limit choices, use progressive disclosure |
| **Fitts's Law** | Time to target depends on distance and size | Make important targets larger and closer |
| **Jakob's Law** | Users spend most time on *other* sites | Match familiar patterns, don't reinvent |
| **Miller's Law** | Working memory holds ~7 items | Chunk information, use hierarchies |
| **Peak-End Rule** | People judge experience by peaks and ending | Design for emotional highs, end on satisfaction |
| **Von Restorff Effect** | Unique items are remembered better | Highlight key actions, use contrast deliberately |

---

## Key Takeaways

- Human memory is limited, leaky, and expensive to use. Design for recognition, not recall.
- Attention is finite and easily fractured. Don't split it unnecessarily.
- Cognitive load theory provides a framework for understanding and reducing mental effort
- Personas keep design decisions grounded in real user needs and behaviors
- HTA decomposes complex tasks into analyzable components
- Cognitive biases aren't bugs in human reasoning—they're predictable patterns to design for

---

## Memory Anchors

- **"Recognition is cheap; recall is expensive."**
- **Working memory: 4±1 chunks, 15-30 seconds**
- **Three loads: Intrinsic (unavoidable), Extraneous (your fault), Germane (productive)**
- **Personas prevent the 'elastic user' problem**
- **Jakob's Law: Users prefer your site to work the same way as all the other sites they already know**

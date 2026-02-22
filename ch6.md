# Chapter 6: Specialized HCI Contexts

## Context Is Everything

The principles of HCI don't change when you move from desktop to mobile, or from typical users to those with disabilities. But their application does. Radically.

A button that's perfectly sized on a 27-inch monitor becomes an infuriating target on a 4-inch screen in bright sunlight. A workflow that suits a seated office worker becomes impossible for someone navigating with a screen reader. Same principles. Different constraints. Different solutions.

---

## Mobile Interface Design: The Pocket Challenge

### Physical Constraints

**Screen Size**
- Less real estate means ruthless prioritization
- Content must survive the "thumb zone" test
- Responsive design isn't optional—it's survival

**Input Methods**
- Touch replaces mouse: imprecise, occludes content, varies by finger size
- No hover state (no "mouse over" tooltips or previews)
- Gestures add power but reduce discoverability

**Environmental Variability**
- Used while walking, in bright sun, one-handed, with gloves
- Interruptions are constant: notifications, calls, environmental hazards
- Network connectivity fluctuates: offline capability matters

### Mobile-First Design

Luke Wroblewski's philosophy: design for mobile constraints first, then enhance.

**Why it works:**
- Forces focus on core functionality
- Ensures performance on limited devices
- Content hierarchy becomes crystal clear
- Desktop enhancement feels luxurious, not essential

### Mobile Patterns

| Pattern | Use Case | Consideration |
|---------|----------|---------------|
| **Bottom Navigation** | Primary app sections | Reachable by thumb; limited to 3-5 items |
| **Hamburger Menu** | Secondary navigation | Low discoverability; prefer visible options |
| **Pull-to-Refresh** | Update content | Standard gesture; no button needed |
| **Infinite Scroll** | Browse feeds | No pagination; but lose footer access |
| **Cards** | Browsable content chunks | Self-contained, scannable, tappable |
| **Floating Action Button (FAB)** | Primary action | Prominent but can obscure content |

### Mobile vs. Desktop: The Fundamental Tensions

| Dimension | Desktop | Mobile |
|-----------|---------|--------|
| **Session length** | Extended, focused | Brief, fragmented |
| **Context** | Stable, seated | Variable, moving |
| **Input precision** | High (mouse) | Lower (touch) |
| **Screen space** | Abundant | Scarce |
| **Multitasking** | Multiple windows | Single foreground app |
| **Connectivity** | Generally stable | Variable, intermittent |
| **Content creation** | Primary | Secondary (except native apps) |
| **Content consumption** | Secondary | Primary |

### The Responsive Mandate

Users expect seamless experiences across devices. Responsive design isn't about scaling—it's about rethinking:

- **Content priority**: What's essential vs. nice-to-have?
- **Interaction model**: Touch vs. mouse vs. keyboard
- **Navigation structure**: Deep hierarchy vs. flat, searchable
- **Performance**: Mobile networks demand optimization

---

## Accessibility: Design for the Edges

Accessibility isn't a feature. It's a quality. Like performance or security, it must be built in, not bolted on.

### The Spectrum of Disability

Disability isn't binary. It's contextual and dimensional:

**Visual**
- Blindness (screen reader users)
- Low vision (magnification, high contrast)
- Color blindness (affects ~8% of males)

**Auditory**
- Deafness (captioning, visual alternatives)
- Hard of hearing (volume controls, clarity)

**Motor**
- Limited fine motor control (large targets, voice control)
- No hand use (switch access, eye tracking, sip-and-puff)
- Tremors (ignore brief contacts, debounce inputs)

**Cognitive**
- Reading difficulties (plain language, visual support)
- Memory limitations (clear wayfinding, error prevention)
- Attention differences (minimize distractions, clear focus)

### The Curb Cut Effect

Features designed for accessibility benefit everyone:

- **Captions**: Essential for Deaf users; also used by hearing people in loud environments
- **High contrast modes**: Help low-vision users; also reduce eye strain in bright light
- **Voice control**: Enables hands-free operation for motor-impaired users; also used by drivers
- **Clear error messages**: Help cognitively; also reduce support burden

### Screen Readers and the Accessibility Tree

Screen readers (JAWS, NVDA, VoiceOver) don't "see" the visual interface. They parse the accessibility tree—a semantic representation of the interface.

**Critical implications:**
- **Semantic HTML matters**: `<button>` not `<div onclick="...">`
- **Alt text is non-negotiable**: Every image needs descriptive text or explicit marking as decorative
- **Focus order must be logical**: Tab navigation follows DOM order, not visual layout
- **ARIA labels bridge gaps**: When native semantics aren't enough, ARIA provides meaning

### Common Accessibility Failures

| Failure | Impact | Fix |
|---------|--------|-----|
| Missing alt text | Screen reader announces "image" with no context | Describe function, not appearance |
| Low color contrast | Text unreadable for low vision or color blind users | Meet WCAG AA ratios (4.5:1 for normal text) |
| Keyboard traps | Keyboard users stuck in modal or widget | Ensure escape routes, logical tab order |
| Missing focus indicators | Keyboard users can't see where they are | Visible focus styles on all interactive elements |
| Form labels missing | Screen reader can't describe input purpose | Associate labels explicitly with inputs |
| Auto-playing media | Unexpected sound disorients screen reader users | Respect `prefers-reduced-motion`, provide pause controls |

### Accessibility Testing

**Automated Tools**
- axe, WAVE, Lighthouse
- Catch ~30% of issues (contrast, missing labels, invalid ARIA)
- Fast, should be integrated into CI/CD

**Manual Testing**
- Keyboard-only navigation (Tab, Enter, Space, Escape, Arrow keys)
- Screen reader testing (NVDA free on Windows, VoiceOver built into macOS/iOS)
- Zoom testing (200%, 400%—does layout break?)

**User Testing**
- Recruit participants with disabilities
- Test with real assistive technology, not simulations
- Compensate appropriately for expertise

---

## Beyond Desktop and Mobile

### Wearables

Smartwatches, fitness trackers, AR glasses:
- **Glanceability**: Information at a glance, no interaction required
- **Limited input**: Small screens, voice, gestures
- **Context-aware**: Location, activity, biometrics inform display

### Voice-First Devices

Smart speakers, in-car systems:
- **No screen**: Audio-only output (or minimal display)
- **Conversational**: Natural language, but constrained vocabulary
- **Privacy considerations**: Always listening vs. wake word

### Kiosks and Public Interfaces

ATMs, ticketing machines, museum displays:
- **Universal access**: All abilities, all languages, all ages
- **Durability**: Withstand weather, vandalism, heavy use
- **Privacy**: Shield displays from shoulder surfing

### Virtual and Augmented Reality

Immersive environments with unique challenges:
- **Spatial UI**: Interfaces in 3D space
- **Motion sickness**: Frame rate, latency, acceleration limits
- **Input**: Hand tracking, controllers, gaze, voice
- **Safety**: Boundary systems, passthrough cameras

---

## Designing for Context: A Framework

When designing for any specialized context, ask:

1. **Physical constraints**: What are the screen, input, and environmental limitations?
2. **Cognitive context**: What's the user's attention level? What else competes for focus?
3. **Temporal patterns**: Brief glances or extended sessions? Interruptible or continuous?
4. **Accessibility needs**: Does this context create temporary disability (bright sun = low vision)?
5. **Technical constraints**: Connectivity, processing power, battery life?

---

## Key Takeaways

- Mobile design requires ruthless prioritization due to screen constraints, environmental variability, and touch input
- Mobile-first forces focus on essential functionality before desktop enhancement
- Accessibility serves users across a spectrum of abilities and creates benefits for all (curb cut effect)
- Screen readers parse semantic structure, not visual appearance—proper HTML and ARIA are essential
- Specialized contexts (wearables, voice, VR) introduce unique constraints that demand context-specific solutions
- Always consider physical, cognitive, temporal, accessibility, and technical constraints when designing for specific contexts

---

## Memory Anchors

- **Mobile: small screens, touch input, variable context, constant interruptions**
- **Curb cut effect: accessibility features benefit everyone**
- **Screen readers parse semantics, not visuals—HTML structure matters**
- **WCAG AA: 4.5:1 contrast ratio for normal text**
- **Context matters: physical, cognitive, temporal, accessibility, technical constraints**

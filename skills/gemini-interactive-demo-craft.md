---
name: gemini-interactive-demo-craft
description: "Build focused interactive demonstrations with explicit state, bounded inputs, accessible controls, and verified outcomes."
---

# Gemini Interactive Demo Craft

Adapt the interactive demonstration approach attributed to Apache-2.0 Gemini DemoLab into an original, focused implementation workflow.

## Procedure

1. Choose one concept to teach and one observable user action that reveals it. Write the expected initial state and the change the user should see.
2. Sketch the smallest useful scene with a clear heading, concise instructions, primary control, output region, and reset action. Separate simulation state from presentation state.
3. Define input ranges, defaults, units, and invariants before adding animation. Clamp invalid values and explain empty, loading, failure, and completed states.
4. Implement a deterministic baseline with local sample data. Label simulated results explicitly; connect live model output only when the task requires it and credentials can stay on a trusted server.
5. Make controls keyboard operable and visibly focused. Provide text equivalents for visual results, announce meaningful state changes without flooding assistive technology, and honor prefers-reduced-motion.
6. Keep updates bounded and coalesce rendering with requestAnimationFrame where needed. Cancel stale asynchronous work and release observers, timers, and listeners when the view closes.
7. Exercise defaults, extremes, repeated activation, reset, narrow layouts, keyboard navigation, and failure recovery. Verify the demonstration teaches the intended concept rather than only producing visual novelty.

## Verification Checklist

- Reset restores a reproducible state and valid input bounds hold.
- Simulated and observed outputs are clearly distinguished.
- Reduced motion and keyboard operation preserve the full lesson.

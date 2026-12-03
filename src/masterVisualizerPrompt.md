Act as an Expert Frontend Developer and Computer Science Educator. I want you to write a single-file HTML/CSS/JS web application that interactively visualizes the algorithm to solve this coding problem:

**Problem:** [Insert LeetCode Link or Problem Description here]
**Visual Metaphor:** [Optional: E.g., "Use 3D bins for workers and blocks for jobs", "Use a binary tree with glowing nodes", "Use a 2D grid like a maze"]

Please build this exactly to the following architectural and layout specifications:

### 1. Layout & UI Structure (Two-Column Workspace)
Use a responsive two-column desktop layout (Left Column: Configuration + Visualization Area; Right Column: Sticky Vertical Teacher's Blackboard) that stacks cleanly into a single column on narrow/mobile screens.

- **Left Column (Main Stage):**
  - **Configuration Panel (Top):** Inputs for the user to change the problem variables (e.g., arrays, target numbers). Include an "Apply Setup" button and a "Randomize!" button.
  - **Visualization Area (Bottom):** The visual representation of the arrays, trees, or graphs.
    - **Embedded Controls Bar (Top of Visualization Area):** Place the playback controls directly inside the top of the Visualization Area, right above the visual stage. Include buttons for "Start Learning!", "Pause/Resume", and "Stop & Reset", plus an "Animation Latency" slider (e.g., 100ms to 3000ms).
    - *Critical CSS:* Give the `body` or bottom container massive bottom padding (at least `120px`) and `overflow: auto` so mobile browser address bars do not cover the visualization. Use `flex-wrap` for elements so they don't break the page if the user inputs large arrays.

- **Right Column — Teacher's Blackboard (Vertical Chat Interface):**
  - A tall, visually distinct, sticky panel (`position: sticky`) on the right side that acts as a live educator.
  - **Pinned `Variables` Header (Top of Blackboard):** A fixed, non-scrolling box showing the live raw math/state (e.g., `left=0, right=10, mid=5`) plus a live step counter.
  - **Scrollable `Teacher Chat Log` (Body of Blackboard):** Instead of overwriting previous explanations, append each step as a new chat message bubble one after the other so the user can scroll back and review earlier decisions. Include a color-coded action badge (e.g., `INIT`, `PUSH`, `POP`, `WAIT`, `DONE`) and step number on each bubble, highlight the latest message, and auto-scroll to the bottom as new messages arrive. Clear the chat log on "Start" or "Reset".

### 2. Execution & Technical Architecture
- **Single File:** All HTML, CSS, and JS must be in one file. Do not use external libraries (no React, no D3). Use standard DOM manipulation.
- **The Real Algorithm:** Do not mock the steps. Write the actual optimal algorithm (e.g., DFS, Binary Search, DP, Monotonic Stack) and weave the UI updates directly into the algorithm's logic.
- **Async/Await Animation:** The algorithm must run inside an `async` function. Create a `sleep(runId)` function that uses `await new Promise(...)` tied to the Speed Slider value to pace the animation.
- **Pause Logic:** Inside the `sleep()` function, include a `while(isPaused)` loop that checks every 100ms so the user can freeze the algorithm mid-execution.
- **Safe Resetting (Run ID):** Maintain a global `currentRunId` integer. Increment it every time "Start" or "Reset" is clicked. Pass `runId` into the algorithm and the `sleep` function. After every `await sleep()`, add a check: `if (!isRunning || currentRunId !== runId) return;`. This prevents visual ghosting/glitches if the user clicks reset and restart rapidly.
- **State Locking:** Disable the config inputs and the "Start" button while the algorithm is running. Re-enable them on completion or reset.

Make the UI look modern, dark-themed, and highly educational. Output the complete code block.

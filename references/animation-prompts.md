# Animation Prompt Templates

A reference for prompting Replit Agent to produce specific animation behaviors in video projects. Use these as building blocks — combine and modify freely.

> **Key rule to always include in your first prompt:** "Do not use CSS transitions, CSS animations, or Tailwind animation classes. All animations must be JS-driven and frame-based so they render correctly to video."

---

## Entrance Animations

**Fade in**
> "Fade in [element] over 0.4 seconds when the scene starts. Use an ease-out curve."

**Slide up on load**
> "Slide [element] up from 60px below its final position and fade in over 0.5 seconds. No CSS transitions — drive it with JS interpolation against elapsed time."

**Staggered list entrance**
> "Animate each [card/icon/item] in with a fade and slide-up. Stagger each item 100ms after the previous one starts. Keep the motion snappy — fast in, no bounce."

**Scale in (pop)**
> "Scale [element] from 0.85 to 1 with a fade over 0.3 seconds. Use an ease-out cubic curve."

**Spring entrance (no bounce)**
> "Animate [element] in with a spring physics feel — fast initial movement, decelerates naturally to rest. No bounce at the end. Think damping: 200, stiffness: 100."

**Spring entrance (bouncy)**
> "Animate [element] in with a bouncy spring feel — it slightly overshoots and settles back. Think damping: 8, stiffness: 100."

**Slide in from bottom**
> "Have [element] jump in from below the frame using a fast spring — quick entry, no bounce, settles into position. Good for cards or modals appearing."

---

## Text Effects

**Word-by-word reveal**
> "Reveal the headline word by word, each word fading in 80ms after the last. Use ease-out on each word."

**Character typewriter**
> "Animate the text as a typewriter — reveal one character every 50ms. Keep a blinking cursor at the end while typing, then leave it blinking after."

**Counter / number roll**
> "Animate the number from 0 to [value] over 1.5 seconds with an ease-out curve. Use JS interpolation, not CSS."

**Highlight underline draw**
> "After the text appears, draw an underline beneath the key phrase from left to right over 0.4 seconds using a width animation from 0% to 100%."

**Scale reveal**
> "The headline starts at scale 0 and scales to 1 over 0.5 seconds with an ease-out cubic curve."

---

## Looping Animations

**Seamless idle loop**
> "Loop this animation every [X] seconds with no visible jump at the restart point. Use a sine wave for smooth back-and-forth."

**Breathing / pulse**
> "Add a subtle scale pulse to [element] — oscillate between scale 1 and 1.03 on a 2 second sine loop."

**Floating / levitate**
> "Make [element] float up and down by 8px on a smooth 3 second sine loop."

**Rotating background orb**
> "Add a slow-rotating gradient orb in the background on a 12 second loop. Keep it subtle — low opacity, blurred."

---

## Transitions Between Scenes

**Cross-fade**
> "Cross-fade between scene 1 and scene 2 over 0.5 seconds. Scene 1 fades out while scene 2 fades in simultaneously."

**Wipe left**
> "Transition to the next scene with a wipe from right to left over 0.4 seconds. Use a clip-path or overflow-hidden approach."

**Slide carousel**
> "Transition between scenes by sliding the current scene out to the left while the next slides in from the right. Use spring physics on the slide — snappy, no bounce."

**3D flip transition**
> "Exit scene 1 by flipping it away from the camera (rotateX from 0 to -90 degrees) around its bottom edge. Use transform-origin: bottom center and a perspective on the parent. Fast spring, no bounce."

**Zoom into next scene**
> "Exit scene 1 by slowly zooming in (scale 1 to 1.08) then cut hard to scene 2."

---

## 3D Transforms

**Subtle 3D tilt**
> "Apply a 3D tilt to [element] — rotateX(10deg) rotateY(10deg). Add perspective: 1000px on the parent container."

**Y-axis rotation over time**
> "Over the duration of the scene, slowly rotate [element] on the Y axis from 10deg to -10deg. Interpolate linearly against elapsed time."

**Scale + rotation entrance**
> "Bring [element] in from below (translateY from 300px to 0) while also scaling from 0.9 to 1, using a fast spring with no bounce."

---

## Stagger Patterns

**Item-by-item stagger**
> "For each item in the list, delay its entrance animation by [N]ms × its index. So item 0 starts immediately, item 1 starts after [N]ms, item 2 after [N*2]ms, etc."

**Output lines stagger (terminal/log feel)**
> "Reveal each line of output one at a time, 50ms apart, after a 0.5 second delay following the triggering action."

**Grid entrance stagger**
> "Animate a grid of [N] items in — stagger each by 80ms, fading up from slightly below. Row by row or left to right."

---

## Emphasis & Attention

**Shake / error state**
> "Add a brief horizontal shake to [element] — oscillate left-right 3 times over 0.4 seconds."

**Glow pulse**
> "Add a glow pulse around [element] — animate box-shadow from 0 to [color] and back on a 1.5 second loop."

**CTA button entrance**
> "After a 1 second delay, fade in the CTA button with a spring scale-in. Then add a subtle glow pulse every 2 seconds."

---

## Timing & Choreography

**Write timing in seconds, not frames**
> "Express all animation durations in seconds (e.g. 0.5s, 1.2s). Convert to the appropriate frame count internally using the video's FPS."

**Delay a specific element**
> "Start animating [element] 0.8 seconds after the scene begins."

**Ease vocabulary**
> Use these phrases to get consistent results:
> - *"ease-out"* — fast start, slow finish. Good for entrances.
> - *"ease-in"* — slow start, fast finish. Good for exits.
> - *"ease-in-out"* — slow both ends. Good for loops and hover states.
> - *"spring, no bounce"* — natural deceleration, physics feel without overshoot.
> - *"spring, bouncy"* — slight overshoot and settle. Playful, high energy.

**Scene duration**
> "This scene should last exactly 4 seconds. Adjust animation timing so it fills that window naturally — don't just add empty time at the end."

**Speed up a scene**
> "This feels slow — tighten all durations by 30% and reduce delays between elements."

---

## Creative Direction (Vibe Prompts)

These work surprisingly well — Agent interprets them into concrete choices.

- *"Make this feel more premium and cinematic."*
- *"This is too safe — make it more aggressive and high-energy."*
- *"Add more breathing room. It feels rushed."*
- *"Make it feel like a Bloomberg or Linear product video."*
- *"The entrance feels cheap. Make it more considered."*
- *"Add subtle depth — like layers are at different distances from the camera."*
- *"Make it feel like a macOS system animation — precise, fast, no bounce."*

---

## Pulling in Brand Assets

**From a URL**
> "Go to [url]. Extract the primary brand colors, font family, and main headline copy. Use these as the foundation for the video."

**From a screenshot**
> "Here's a screenshot of our homepage. Match this layout and color palette for the opening scene."

**From a design token file**
> "I'll paste our theme.js file. Use these color and spacing tokens throughout."

**Logo usage**
> "Use the attached logo PNG (transparent background). Place it top-left, fade it in at 0.3 opacity as a watermark."

---

## Export & Format Variants

**Standard export**
> "Export the final video as MP4 at 1080p, 30fps."

**Square format (social feed)**
> "Reformat this for a 1:1 aspect ratio for Instagram feed. Adjust layouts so nothing gets cropped."

**Vertical format (Stories / Reels)**
> "Create a 9:16 version for Instagram Reels. Stack elements vertically and increase font sizes."

**Looping GIF / embed**
> "Make a 3-second looping version of the hero animation for use as a website embed."

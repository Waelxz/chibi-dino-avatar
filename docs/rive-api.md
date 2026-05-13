# Diabo Rive API Reference

How to drive the `diabo.riv` avatar from a React app using `@rive-app/react-runtime`.

## File contents

- **Artboard**: `Artboard` (single)
- **State Machine**: `Diabo` (9 parallel layers — automatically composes)
- **ViewModel**: `DiaboCon` with one default `Instance`

## Setup

```bash
npm install @rive-app/react-runtime
```

```tsx
import { useRive, useViewModelInstance, useViewModelInstanceNumber, useViewModelInstanceBoolean } from '@rive-app/react-runtime';

function Diabo() {
  const { rive, RiveComponent } = useRive({
    src: '/diabo.riv',
    artboard: 'Artboard',
    stateMachines: 'Diabo',
    autoplay: true,
    autoBind: true,        // auto-bind default DiaboCon instance
  });

  return <RiveComponent style={{ width: 400, height: 400 }} />;
}
```

## ViewModel — `DiaboCon`

| Property | Type | Range | Default | Effect |
|---|---|---|---|---|
| `mouthState` | number | 0–8 | 0 | Mouth pose (see table below) |
| `eyebrowMood` | number | 0–4 | 0 | Brow expression (0=neutral, 1=happy, 2=sad, 3=worried, 4=judging) |
| `eyelidState` | number | 0–1 | 0 | 0=open, 1=half-closed |
| `isTalking` | bool | — | false | Activates Talk loop, overrides mouth pose |
| `isThinking` | bool | — | false | Slow blink + pupils up + small_o mouth |
| `lookX` | number | -6..6 px | 0 | Pupil X offset (additive over autonomous saccades) |
| `lookY` | number | -4..4 px | 0 | Pupil Y offset |
| `headTurn` | number | -0.04..0.04 rad | 0 | Head rotation (~±2.3°) |
| `happiness` | number | 0..1 | 0 | Tail wags when > 0.3 |

### Mouth state values

| State # | Mouth shape |
|---|---|
| 0 | mouth_closed (default) |
| 1 | mouth_smile |
| 2 | mouth_open |
| 3 | mouth_open_big |
| 4 | mouth_open_small_o |
| 5 | mouth_smile_closed |
| 6 | mouth_smirk |
| 7 | mouth_sad_worried |
| 8 | mouth_sad_small |

## React hook — drive the avatar

```tsx
import { useEffect } from 'react';
import {
  useRive,
  useViewModelInstance,
  useViewModelInstanceNumber,
  useViewModelInstanceBoolean,
} from '@rive-app/react-runtime';

export function useDiabo({ src = '/diabo.riv' } = {}) {
  const { rive, RiveComponent } = useRive({
    src,
    artboard: 'Artboard',
    stateMachines: 'Diabo',
    autoplay: true,
    autoBind: true,
  });

  const vmi = useViewModelInstance(undefined, { rive });

  // Numbers
  const mouthState   = useViewModelInstanceNumber('mouthState',   vmi);
  const eyebrowMood  = useViewModelInstanceNumber('eyebrowMood',  vmi);
  const eyelidState  = useViewModelInstanceNumber('eyelidState',  vmi);
  const lookX        = useViewModelInstanceNumber('lookX',        vmi);
  const lookY        = useViewModelInstanceNumber('lookY',        vmi);
  const headTurn     = useViewModelInstanceNumber('headTurn',     vmi);
  const happiness    = useViewModelInstanceNumber('happiness',    vmi);

  // Booleans
  const isTalking    = useViewModelInstanceBoolean('isTalking',   vmi);
  const isThinking   = useViewModelInstanceBoolean('isThinking',  vmi);

  return {
    RiveComponent,
    rive,
    setMouthState:  (n) => mouthState.setValue(n),
    setEyebrowMood: (n) => eyebrowMood.setValue(n),
    setEyelidState: (n) => eyelidState.setValue(n),
    setLookX:       (n) => lookX.setValue(n),
    setLookY:       (n) => lookY.setValue(n),
    setHeadTurn:    (n) => headTurn.setValue(n),
    setHappiness:   (n) => happiness.setValue(n),
    setIsTalking:   (b) => isTalking.setValue(b),
    setIsThinking:  (b) => isThinking.setValue(b),
  };
}
```

## Common usage patterns

### Mouse-follow gaze

```tsx
function GazeTracker({ setLookX, setLookY, setHeadTurn }) {
  useEffect(() => {
    const onMove = (e) => {
      // normalize to -1..1 from window center
      const nx = (e.clientX / window.innerWidth) * 2 - 1;
      const ny = (e.clientY / window.innerHeight) * 2 - 1;
      setLookX(nx * 6);            // pupils ±6px
      setLookY(ny * 4);            // pupils ±4px
      setHeadTurn(nx * 0.035);     // head ±2°
    };
    window.addEventListener('mousemove', onMove);
    return () => window.removeEventListener('mousemove', onMove);
  }, [setLookX, setLookY, setHeadTurn]);
  return null;
}
```

### Speech / lipsync (audio-driven)

```tsx
// On message start
setIsTalking(true);
// Drive specific phonemes via mouthState if doing per-syllable lipsync,
// otherwise the built-in Talk loop runs while isTalking=true
setMouthState(2); // mouth_open at "ah" sound
setMouthState(4); // mouth_open_small_o at "oh" sound
// On message end
setIsTalking(false);
```

### Thinking indicator (while AI is generating)

```tsx
setIsThinking(true);
// Diabo: slower blinks + pupils drift up + small_o mouth
// ...
setIsThinking(false);
```

### Compound expression presets

```tsx
const presets = {
  neutral:    () => { setMouthState(0); setEyebrowMood(0); setEyelidState(0); },
  happy:      () => { setMouthState(1); setEyebrowMood(1); setHappiness(1); },
  sad:        () => { setMouthState(8); setEyebrowMood(2); setHappiness(0); },
  worried:    () => { setMouthState(7); setEyebrowMood(3); },
  tired:      () => { setMouthState(0); setEyebrowMood(2); setEyelidState(1); },
  unamused:   () => { setMouthState(0); setEyebrowMood(0); setEyelidState(1); },
  suspicious: () => { setMouthState(6); setEyebrowMood(4); setEyelidState(1); },
  excited:    () => { setMouthState(3); setEyebrowMood(1); setHappiness(1); setIsTalking(true); },
};
```

## State machine architecture (read-only reference)

The `Diabo` state machine has **9 parallel layers**. Layers compose: each owns specific properties, no conflicts. You don't manage layers directly — just set VM values.

| # | Layer | Driven by | Owns |
|---|---|---|---|
| 1 | MouthPoseLayer | `mouthState` | Opacity of all 9 mouth shapes |
| 2 | TalkLayer | `isTalking` | Talk loop (overrides mouths during talking) |
| 3 | BreatheLayer | always plays | Body scaleY, head bob+tilt |
| 4 | TailLayer | `happiness > 0.3` | Tail rotation |
| 5 | EyeIdleLayer | always plays | Autonomous pupil saccades + parallax glance |
| 6 | EyelidStateLayer | `eyelidState` | Half-lid opacity |
| 7 | EyebrowLayer | `eyebrowMood` | Brow position + rotation |
| 8 | BlinkLayer | `isThinking` | Blink (default) ↔ BlinkSlow swap |
| 9 | ThinkLayer | `isThinking` | Pupils up + small_o mouth |

## Hierarchy notes

- All face elements (eyes, brows, eyelids, mouths, gaze_offset, spikes_head) are children of the `head` node.
- Head bob, head tilt (Breathe), and `headTurn` (databind) propagate to the entire face.
- Pupils live inside `gaze_offset` (also under head). `lookX/lookY` databind to `gaze_offset.x/y` adds offset on top of EyeIdle's autonomous saccades.

## Layer composition (FYI)

- `TalkLayer` overrides `MouthPoseLayer` when `isTalking=true` (sets all 9 mouth opacities).
- `ThinkLayer` overrides mouth poses with `mouth_open_small_o` when `isThinking=true`.
- `EyeIdle` and gaze databinding compose **additively** for pupils — no conflict.

## If you want pure manual gaze (no autonomous saccades)

```tsx
useEffect(() => {
  if (!rive) return;
  const sm = rive.stateMachineInputs?.('Diabo'); // if exposed
  // OR access via rive.stateMachineByName / direct layer API
  // Disable EyeIdleLayer programmatically
}, [rive]);
```

By default keep them enabled — autonomous saccades on top of mouse-follow look more alive.

## Performance

- Single `.riv` file, single `useRive` instance per avatar
- All animation runs in WebGL via Rive runtime (~60 FPS)
- VM property updates are cheap; you can set them every frame if needed

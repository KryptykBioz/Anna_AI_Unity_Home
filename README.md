# Anna AI — Unity VRM Avatar Controller

A WebSocket-based bridge that lets an AI agent control a VRM 1.0 avatar in a Unity environment in real time. The agent sends JSON commands over a local WebSocket connection to drive facial expressions, procedural body animations, Animator-driven preset clips, and avatar locomotion.

---

## System Overview

```
Anna AI Agent (Python)
    └── unity_controller/tool.py       # Anna AI tool — sends WebSocket commands
            │
            │  ws://127.0.0.1:19192
            ▼
Unity Build (Anna_AI Home.exe)
    ├── AgentSimpleController.cs       # Main entry point — WebSocket server + command dispatch
    ├── SimpleWebSocketServer.cs       # RFC 6455 WebSocket server (no external packages)
    ├── ProceduralAvatarController.cs  # IK/bone-driven gesture animations
    ├── AgentAnimations.cs             # Extended procedural animation library
    ├── AgentAnimationsAdditions.cs    # Additional gesture variants
    └── OrbitCamera.cs                 # Orbit/pan/zoom camera (mouse-controlled)
```

The Unity build hosts a WebSocket server that listens for commands. The Python tool connects as a client, sends JSON command frames, and receives JSON responses. All WebSocket framing is handled internally — no Unity packages or external libraries are required on the Unity side.

---

## Unity Build Setup

### Prerequisites

- Windows 10/11 (x64)
- The complete `Anna_AI Home` build directory (do not run the `.exe` from a different location)
- Port `19192` available on localhost (not firewalled or in use)

### Running the Build

1. Open the `Anna_AI Home` directory.
2. Launch `Anna_AI Home.exe`.
3. The Unity console (visible in `output_log.txt` in `%AppData%\..\LocalLow\`) will print:

```
[Agent] READY -> ws://127.0.0.1:19192
[Agent] Preset animations: N loaded
[Agent] Loop animations: N loaded
```

The WebSocket server starts automatically on launch. No additional configuration is required.

### Camera Controls

The `OrbitCamera` is mouse-driven:

| Input | Action |
|---|---|
| Right-click + drag | Rotate around avatar |
| Middle-click + drag | Pan target point |
| Left-click + drag | Pan target point |
| Scroll wheel | Zoom in/out |
| `F` key | Snap focus back to avatar |

---

## Anna AI Tool Setup

### File Locations

```
BASE/tools/installed/unity_controller/
    tool.py           # Tool implementation
    component.py      # GUI panel (tkinter)
    information.json  # Tool metadata and command schema
```

### Dependencies

```
pip install websockets
```

### Configuration

The tool reads connection settings from the Anna AI config system. Defaults:

| Setting | Default | Description |
|---|---|---|
| `unity_websocket_url` | `ws://127.0.0.1:19192` | WebSocket endpoint |
| `unity_connection_timeout` | `5.0` | Seconds before connection attempt times out |

To override, set these in your Anna AI config object before the tool initializes.

### Enabling the Tool

In `information.json`, set:

```json
"control_variable_name": "USE_UNITY_CONTROL",
"control_variable_value": true
```

Or enable it through the Anna AI GUI tool manager.

---

## Command Reference

All commands follow this JSON structure sent from the Python tool:

```python
{"tool": "unity.<command>", "args": [...]}
```

### Emotions

Sets a VRM 1.0 facial expression via blend shape weights.

```python
{"tool": "unity.emotion", "args": ["happy"]}
{"tool": "unity.emotion", "args": ["happy", 0.8]}   # with intensity 0.0–1.0
```

| Value | Description |
|---|---|
| `happy` | Smile expression |
| `angry` | Angry expression |
| `sad` | Sad expression |
| `surprised` | Surprised expression |
| `relaxed` | Calm/relaxed expression |
| `neutral` | Resets to neutral |

### Animations

Plays either a procedural gesture or an Animator preset clip. The system automatically determines which type based on the animation name.

```python
{"tool": "unity.animation", "args": ["wave"]}
{"tool": "unity.animation", "args": ["laugh"]}
{"tool": "unity.animation", "args": ["idle_loop"]}
```

**Procedural gestures** (bone-driven, no Animator clip required):

| Name | Description |
|---|---|
| `wave` | Raises and waves right hand |
| `nod` | Head nod (agreement) |
| `shake_head` / `head_shake` | Side-to-side head shake |
| `bow` | Forward spine bow |
| `shrug` | Both arms raise with head tilt |
| `think` | Hand-to-chin thinking pose |
| `point` | Points right arm toward target |
| `reach` | Reaches toward a named scene object |

**Animator preset clips** (must be present in the Animator Controller):

Loop animations (set as persistent default and crossfade on return):

| Name |
|---|
| `idle_loop` |
| `angry_idle_loop` |
| `casual_walking_loop` |

One-shot animations (play once, then return to current loop):

| Name | Name | Name |
|---|---|---|
| `head_shake` | `being_cocky` | `clapping` |
| `nod_once` | `angry_hands_on_waist` | `fist_pump` |
| `swing_body` | `brave_hands_on_chest` | `laugh` |
| `blow_kiss` | `calm_hands_on_back` | `turn_left` |
| `look_away_left` | | `turn_right` |

### Movement

```python
# Move to exact world coordinates
{"tool": "unity.goto_location", "args": [x, y, z]}

# Move in a relative direction
{"tool": "unity.move_direction", "args": ["forward", 2.5]}
{"tool": "unity.walk_direction", "args": ["left", 1.0]}
{"tool": "unity.run_direction", "args": ["back", 3.0]}

# Face a direction without moving
{"tool": "unity.face_direction", "args": ["right"]}

# Stop all movement immediately
{"tool": "unity.stop_movement", "args": []}
```

Valid directions: `forward`, `back`, `left`, `right`

Movement speeds: `walk_direction` uses walk speed, `run_direction` uses run speed, `move_direction` uses default speed.

---

## WebSocket Protocol

The server (`SimpleWebSocketServer.cs`) implements RFC 6455 WebSocket framing natively. All messages are UTF-8 JSON.

### Internal Command Types (Unity-side)

These are the raw command types dispatched inside Unity. The Python tool handles translation automatically.

| Type | Description |
|---|---|
| `health` | Returns server status, avatar name, VRM state, available animations |
| `context` | Returns current avatar position, active animation, visible objects, idle time |
| `emotion` | Sets VRM blend shape expression |
| `gesture` | Triggers a procedural bone animation |
| `preset` | Plays an Animator Controller clip |
| `goto_location` | Moves avatar to world XYZ |
| `move_direction` | Moves avatar in a relative direction at default speed |
| `walk_direction` | Moves avatar in a relative direction at walk speed |
| `run_direction` | Moves avatar in a relative direction at run speed |
| `face_direction` | Rotates avatar to face a cardinal direction |
| `stop_movement` | Cancels active movement coroutine |

### Health Check Response Example

```json
{
  "status": "success",
  "avatarName": "Anna",
  "vrmConnected": true,
  "emotions": ["happy", "angry", "sad", "surprised", "relaxed", "neutral"],
  "gestures": ["wave", "nod", "shake_head", "bow", "shrug", "think", "point", "reach"],
  "presetAnimations": ["idle_loop", "casual_walking_loop", "laugh", "clapping", ...]
}
```

---

## Architecture Notes

### Animation Priority System

`AgentSimpleController` manages three animation layers with automatic conflict prevention:

1. **Procedural animations** (`AgentAnimations` / `ProceduralAvatarController`) — when active, the Unity `Animator` component is disabled so bone transforms are not overwritten by Animator clips.
2. **Preset one-shots** — play via `CrossFade`, then automatically return to the current loop animation using `PlayAnimationWithLoopReturn`.
3. **Loop animations** — set as the persistent default. When a one-shot or procedural finishes, the system crossfades back to the active loop.

### Idle Behaviors

`AgentSimpleController` runs two automatic background coroutines regardless of agent commands:

- **Continuous blink** — randomized blink interval (default: 3.5s ± 2.0s variation) using VRM `BlinkLeft`/`BlinkRight` blend shapes.
- **Continuous sway** — subtle breathing/body sway using spine bone rotation (default: 0.5° amplitude, 0.8 Hz).

Both behaviors pause automatically when procedural animations are active and resume afterward.

### Adding Animations to the Animator

The system reads available clips from the `RuntimeAnimatorController` at startup via `ExtractPresetAnimations()`. To add new animations:

1. Add the clip to the Animator Controller in Unity.
2. Name clips ending in `_loop` to register them as looping animations; all others register as one-shots.
3. Rebuild the Unity project and replace the build.

The Python tool's GUI (`component.py`) dynamically populates its buttons from the health check response, so new animations appear automatically without any Python-side changes.

### Porting to a Different VRM Model

1. Replace the VRM asset in the Unity project.
2. Ensure the replacement has a `Vrm10Instance` component and a humanoid `Animator`.
3. Rebuild. `AgentSimpleController` auto-detects both components on startup.

The `OrbitCamera` auto-detects the avatar via `AnnaSimpleController` component search or a GameObject named `AnnaAvatar`.

---

## Troubleshooting

**Tool reports "not connected" on startup**
The tool attempts connection 3 times with 1-second delays. This is expected if Unity takes time to load. The tool retries automatically on first use. You can also trigger a manual reconnect via the GUI panel's Connect button.

**Expressions not changing**
Confirm `vrmConnected: true` in the health check response. If false, the `Vrm10Instance` component was not found on the avatar GameObject.

**Procedural animations not working**
The Animator's avatar must be configured as Humanoid (not Generic). Check the Unity console for `[Agent] Procedural animations READY!` on startup.

**Port 19192 already in use**
Change `serverPort` on the `AgentSimpleController` component in the Unity scene, rebuild, and update `unity_websocket_url` in Anna AI config to match.

**Animation returns to wrong loop**
The current loop is tracked in `currentLoopAnimation` (default: `idle_loop`). Playing any `_loop` animation via the `animation` command updates this default.
# Vox — Natural Language macOS Desktop Control

## Overview

Vox is a macOS menubar application that lets users control their desktop using natural language voice commands. It captures speech via a local Whisper model, takes a screenshot of the current screen, sends both to Claude's API with vision and computer use capabilities, and executes the returned cursor/keyboard actions to accomplish the user's goal.

The user speaks naturally — "close the window on the left," "turn up the YouTube volume," "put the terminal and browser side by side" — and Vox does it by seeing the screen and clicking/typing just like a human would.

## Architecture

### Components

```
┌─────────────────────────────────────────────────────┐
│                    Vox (Swift)                       │
│                                                      │
│  ┌──────────┐  ┌──────────┐  ┌───────────────────┐  │
│  │ Audio    │  │ Screen   │  │ Input Synthesis   │  │
│  │ Capture  │  │ Capture  │  │ (CGEvent)         │  │
│  │          │  │          │  │                   │  │
│  │ - Mic    │  │ - Screen │  │ - move_cursor     │  │
│  │   input  │  │   shot   │  │ - left_click      │  │
│  │ - VAD    │  │ - Window │  │ - right_click     │  │
│  │ - Hotkey │  │   list   │  │ - double_click    │  │
│  │   toggle │  │ - Cursor │  │ - click_and_drag  │  │
│  └────┬─────┘  │   pos    │  │ - scroll          │  │
│       │        └────┬─────┘  │ - type_text       │  │
│       ▼             │        │ - keystroke        │  │
│  ┌──────────┐       │        └───────┬───────────┘  │
│  │ Local    │       │                ▲              │
│  │ Whisper  │       │                │              │
│  │ (mlx-    │       │                │              │
│  │  whisper │       │                │              │
│  │  or      │       │                │              │
│  │  whisper │       │                │              │
│  │  .cpp)   │       │                │              │
│  └────┬─────┘       │                │              │
│       │             │                │              │
│       ▼             ▼                │              │
│  ┌──────────────────────────────┐    │              │
│  │      Command Router          │    │              │
│  │                              │    │              │
│  │  utterance + screenshot      │    │              │
│  │  + window context            │    │              │
│  │                              │    │              │
│  │  Routes to:                  │    │              │
│  │  - Local fast path (simple)  │────┘              │
│  │  - Claude API (complex)      │────┐              │
│  └──────────────────────────────┘    │              │
│                                      │              │
│  ┌──────────────────────────────┐    │              │
│  │      Claude API Client       │◄───┘              │
│  │                              │                   │
│  │  - Sends screenshot + text   │                   │
│  │  - Receives action sequence  │                   │
│  │  - Handles verify loop       │───────────────┐   │
│  └──────────────────────────────┘               │   │
│                                                  │   │
│  ┌──────────────────────────────┐               │   │
│  │      Action Executor         │◄──────────────┘   │
│  │                              │                   │
│  │  - Executes action sequence  │                   │
│  │  - Screenshots for verify    │                   │
│  │  - Retries on failure        │                   │
│  │  - Updates HUD               │                   │
│  └──────────────────────────────┘                   │
│                                                      │
│  ┌──────────────────────────────┐                   │
│  │      HUD Overlay             │                   │
│  │                              │                   │
│  │  - Listening indicator       │                   │
│  │  - Transcription preview     │                   │
│  │  - Action confirmation       │                   │
│  │  - Disambiguation prompts    │                   │
│  │  - Error display             │                   │
│  └──────────────────────────────┘                   │
└─────────────────────────────────────────────────────┘
```

### Data Flow

1. User presses hotkey (default: right Option hold) or says wake word
2. Audio capture begins, streams to local Whisper
3. User releases hotkey (or silence detected via VAD)
4. Whisper returns transcription
5. Command Router evaluates utterance:
   - If simple command (open app, media key, volume): execute locally, skip API
   - If complex command (needs screen awareness): take screenshot, gather window context, send to Claude
6. Claude API returns action sequence
7. Action Executor runs each action in sequence
8. If verification requested: screenshot after execution, send back to Claude to confirm
9. HUD shows result or error
10. If verification fails: retry up to 2 more times, then report failure to user

## Component Specifications

### 1. Audio Capture & Speech-to-Text

**Implementation:** Use `AVAudioEngine` for mic capture. Run `whisper.cpp` (via the Swift C bindings) or `mlx-whisper` for transcription. Model: `large-v3-turbo` for accuracy, `base.en` as a fallback for speed.

**Hotkey behavior:**
- Hold right Option: listen while held, transcribe on release
- Double-tap right Option: toggle continuous listening on/off
- Configurable in preferences

**Voice Activity Detection:** Use WebRTC VAD or `silero-vad` to detect when the user has finished speaking in continuous listening mode. End-of-speech triggers transcription.

**Output:** UTF-8 string of the transcribed utterance.

### 2. Screen Capture & Context

**Screenshot:** Use `CGWindowListCreateImage` to capture the current display. Scale to a max of 1920px wide before sending to API (reduces token cost and latency while preserving enough detail for UI element identification). Capture at 72 DPI. Send as JPEG at quality 85 to reduce payload size.

**Window context** (gathered via `CGWindowListCopyWindowInfo` and `NSWorkspace`):

```swift
struct WindowInfo {
    let appName: String
    let windowTitle: String
    let frame: CGRect        // position and size on screen
    let isOnScreen: Bool
    let isMinimized: Bool
    let ownerPID: pid_t
    let windowLayer: Int     // to determine stacking order
}
```

**Cursor position:** Via `NSEvent.mouseLocation`, converted to screen coordinates.

**Audio state:** Use `NSWorkspace` to determine which apps are running. For "what's playing audio," use CoreAudio's `AudioObjectGetPropertyData` to check which processes have active audio streams.

**Context payload** assembled by Screen Capture module:

```json
{
    "screenshot": "<base64 jpeg>",
    "display": {
        "width": 2560,
        "height": 1440,
        "scale_factor": 2,
        "screenshot_scale": 0.75
    },
    "cursor": {"x": 500, "y": 300},
    "windows": [
        {
            "app": "Google Chrome",
            "title": "YouTube - Chill Beats",
            "frame": {"x": 100, "y": 44, "w": 1200, "h": 800},
            "focused": true,
            "minimized": false,
            "layer": 0
        }
    ],
    "audio_active_apps": ["Google Chrome", "Spotify"],
    "frontmost_app": "Google Chrome"
}
```

### 3. Command Router

A local classifier that decides whether to handle a command locally or send it to Claude.

**Local fast path patterns** (regex or simple keyword matching):

```
"open {app_name}" → NSWorkspace.shared.launchApplication(appName)
"switch to {app_name}" → NSRunningApplication.activate()
"quit {app_name}" → NSRunningApplication.terminate()
"volume up/down" → media key event (NX_KEYTYPE_SOUND_UP/DOWN)
"mute" → media key event (NX_KEYTYPE_MUTE)
"play" / "pause" → media key event (NX_KEYTYPE_PLAY)
"next track" / "previous track" → media key events
"brightness up/down" → media key events
"screenshot" → screencapture shell command
"lock screen" → CGSession
"toggle dark mode" → AppleScript one-liner
```

These execute in <100ms with no API call.

Everything else goes to Claude. The router should be conservative — if there's any ambiguity about whether a command can be handled locally, send it to Claude. False local handling is worse than a slightly slower API call.

### 4. Claude API Client

**API endpoint:** Anthropic Messages API with vision.

**Model selection:**
- Default: `claude-sonnet-4-20250514` — best balance of vision accuracy and speed
- Option to use `claude-haiku-4-5-20250929` for faster response on simpler commands
- Model routing: if the utterance is short (<5 words) and the window context is simple (<3 windows), use Haiku. Otherwise use Sonnet.

**System prompt:**

```
You are Vox, a macOS desktop control assistant. You receive:
1. A screenshot of the user's current screen
2. A natural language command from the user
3. Metadata about windows, cursor position, and audio state

Your job: determine what cursor/keyboard actions to perform to accomplish the user's command.

RESPONSE FORMAT — return valid JSON only, no markdown fencing:
{
    "plan": "Brief description of what you'll do and why",
    "actions": [
        {"action": "move_cursor", "x": 100, "y": 200},
        {"action": "left_click"},
        {"action": "type_text", "text": "hello"},
        {"action": "keystroke", "key": "return", "modifiers": ["command"]},
        {"action": "scroll", "x": 500, "y": 400, "direction": "down", "amount": 3},
        {"action": "click_and_drag", "from_x": 100, "from_y": 200, "to_x": 300, "to_y": 200},
        {"action": "wait", "ms": 500},
        {"action": "double_click", "x": 100, "y": 200},
        {"action": "right_click", "x": 100, "y": 200}
    ],
    "verify": true,
    "confidence": 0.95,
    "needs_disambiguation": false,
    "disambiguation_question": null
}

RULES:
- Coordinates are in the screenshot's pixel space. The screenshot dimensions and scale factor are provided in the metadata.
- To convert screenshot coordinates to actual screen coordinates, the executor will multiply by (1 / screenshot_scale) and account for display scale_factor. You should specify coordinates as they appear in the screenshot image.
- Prefer clicking visible UI elements over keyboard shortcuts. Keyboard shortcuts are acceptable for well-known universal shortcuts (Cmd+W to close, Cmd+Q to quit, Cmd+Tab to switch apps, etc).
- When the user refers to spatial positions ("the window on the left", "the bottom one"), resolve them using both the screenshot and the window metadata.
- When the user says "this window" or "this app", they mean the focused/frontmost one.
- If you cannot identify the target with confidence, set needs_disambiguation to true and provide a disambiguation_question that the HUD will show to the user.
- For multi-step interactions (e.g., clicking a menu then a menu item), include wait actions between steps to allow UI to update. Typical waits: 300ms after clicking a menu, 200ms after hovering.
- Set verify to true when the action modifies visible UI state (window moves, closes, content changes). Set to false for simple actions like typing text or pressing a key.
- If the command is impossible or doesn't make sense, return an empty actions array and explain in the plan field.
- Do NOT include any text outside the JSON object in your response.
```

**Request construction:**

```json
{
    "model": "claude-sonnet-4-20250514",
    "max_tokens": 1024,
    "system": "<system prompt above>",
    "messages": [
        {
            "role": "user",
            "content": [
                {
                    "type": "image",
                    "source": {
                        "type": "base64",
                        "media_type": "image/jpeg",
                        "data": "<screenshot base64>"
                    }
                },
                {
                    "type": "text",
                    "text": "COMMAND: \"turn the YouTube video volume up\"\n\nCONTEXT:\n{\"display\":{\"width\":2560,\"height\":1440,\"scale_factor\":2,\"screenshot_scale\":0.75},\"cursor\":{\"x\":500,\"y\":300},\"windows\":[...],\"audio_active_apps\":[\"Google Chrome\"],\"frontmost_app\":\"Google Chrome\"}"
                }
            ]
        }
    ]
}
```

**Streaming:** Enable streaming responses. Parse action objects as they arrive so execution can begin before the full response is complete.

**Verification loop:** When `verify` is true, after executing all actions:
1. Wait 500ms for UI to settle
2. Take new screenshot
3. Send to Claude with: "VERIFICATION: The previous command was '{utterance}'. Here is the screen after executing the actions. Did the action succeed? If not, provide corrected actions. If yes, respond with `{"verified": true}`."
4. If correction actions returned, execute them
5. Max 3 total attempts

### 5. Action Executor

**Implementation:** Swift module using `CGEvent` and Quartz Event Services.

```swift
protocol ActionExecutor {
    func moveCursor(to point: CGPoint)
    func leftClick(at point: CGPoint?)       // nil = click at current position
    func rightClick(at point: CGPoint?)
    func doubleClick(at point: CGPoint?)
    func clickAndDrag(from: CGPoint, to: CGPoint, duration: TimeInterval)
    func scroll(at point: CGPoint, direction: ScrollDirection, amount: Int)
    func typeText(_ text: String)
    func keystroke(key: CGKeyCode, modifiers: CGEventFlags)
    func wait(ms: Int) async
    func screenshot() -> CGImage
}
```

**Coordinate translation:** Claude returns coordinates in screenshot pixel space. The executor translates:

```
screen_x = screenshot_x / screenshot_scale
screen_y = screenshot_y / screenshot_scale
```

**Safety:** Before executing any action, validate that coordinates are within screen bounds. Log all actions for debugging. Provide a global "panic" hotkey (e.g., triple-press Escape) that immediately cancels any in-progress action sequence.

**CGEvent creation:**

```swift
func leftClick(at point: CGPoint?) {
    let location = point ?? currentCursorPosition()
    let mouseDown = CGEvent(mouseEventSource: nil, mouseType: .leftMouseDown,
                             mouseCursorPosition: location, mouseButton: .left)
    let mouseUp = CGEvent(mouseEventSource: nil, mouseType: .leftMouseUp,
                           mouseCursorPosition: location, mouseButton: .left)
    mouseDown?.post(tap: .cghidEventTap)
    usleep(50000) // 50ms between down and up
    mouseUp?.post(tap: .cghidEventTap)
}
```

**Text typing:** Use `CGEvent` for each character, handling modifiers for uppercase and special characters. For long strings, use the clipboard (copy text to pasteboard, Cmd+V) to avoid slow character-by-character typing.

### 6. HUD Overlay

**Implementation:** `NSPanel` (floating, non-activating, transparent background) displayed at the top center of the active screen.

**States:**

```
┌─────────────────────────────────────┐
│ IDLE: Nothing shown                  │
├─────────────────────────────────────┤
│ LISTENING: ● (pulsing blue dot)      │
│ + live transcription text below      │
├─────────────────────────────────────┤
│ PROCESSING: ● (pulsing amber dot)    │
│ "turn the YouTube volume up"         │
├─────────────────────────────────────┤
│ SUCCESS: ✓ Turned up YouTube volume  │
│ (fades after 1.5s)                   │
├─────────────────────────────────────┤
│ DISAMBIGUATION:                      │
│ "Which terminal window?"             │
│ [1] ~/projects - zsh                 │
│ [2] ~/Downloads - bash               │
│ (windows highlighted with overlays)  │
├─────────────────────────────────────┤
│ ERROR: ✗ Couldn't find volume slider │
│ (fades after 3s)                     │
└─────────────────────────────────────┘
```

**Styling:** Dark translucent background (`NSVisualEffectView` with `.hudWindow` material), white text, SF Pro font, rounded corners. Small — max 400px wide. Non-interactive except during disambiguation (where number keys or voice selects an option).

**Window level:** `NSWindow.Level.floating` so it stays above all other windows. Set `collectionBehavior` to `.canJoinAllSpaces` so it appears on all Spaces/desktops.

### 7. Menubar App

**Implementation:** Standard `NSStatusItem` with dropdown menu.

**Menu items:**
- Status indicator (Listening / Ready / Disabled)
- Toggle listening on/off
- Preferences...
- Recent commands (last 10, with re-run option)
- Usage this session (API calls, tokens)
- Quit Vox

### 8. Preferences

Window with tabs:

**General:**
- Hotkey configuration (record shortcut)
- Launch at login toggle
- HUD position (top center, top right, bottom center)
- Confirmation behavior: Always / Only destructive actions / Never

**Speech:**
- Whisper model selection (base.en / small.en / large-v3-turbo)
- Microphone selection
- Language
- Push-to-talk vs. voice activity detection mode

**API:**
- Anthropic API key field
- Model preference (Sonnet / Haiku / auto-route)
- Monthly usage display / budget cap

**Privacy:**
- Enable/disable screenshot blur for sensitive regions
- Exclude specific apps from screenshots (they appear as solid rectangles)
- Clear command history
- Local-only mode toggle (uses local LLM, disables Claude API)

**Advanced:**
- Verification loop on/off
- Max retry attempts
- Action execution speed (delay between actions)
- Debug logging toggle
- Export action log

## Permissions Required

The app needs these macOS permissions (requested at first launch with clear explanations):

1. **Accessibility** (System Settings → Privacy & Security → Accessibility) — required for CGEvent input synthesis (moving cursor, clicking, typing)
2. **Screen Recording** (System Settings → Privacy & Security → Screen Recording) — required for CGWindowListCreateImage screenshots
3. **Microphone** (System Settings → Privacy & Security → Microphone) — required for audio capture

The first-launch experience should guide the user through granting each permission with clear explanations of why each is needed and a "Check Permissions" button that verifies all three are granted before proceeding.

## Project Structure

```
Vox/
├── Vox.xcodeproj
├── Vox/
│   ├── App/
│   │   ├── VoxApp.swift              # App entry point, menubar setup
│   │   ├── AppDelegate.swift         # Lifecycle, permissions check
│   │   └── Constants.swift           # App-wide constants
│   ├── Audio/
│   │   ├── AudioCapture.swift        # AVAudioEngine mic capture
│   │   ├── WhisperTranscriber.swift  # whisper.cpp Swift bridge
│   │   ├── VoiceActivityDetector.swift
│   │   └── HotkeyManager.swift      # Global hotkey registration
│   ├── Screen/
│   │   ├── ScreenCapture.swift       # Screenshot via CGWindowList
│   │   ├── WindowEnumerator.swift    # Window list + metadata
│   │   └── AudioStateMonitor.swift   # Which apps are playing audio
│   ├── Brain/
│   │   ├── CommandRouter.swift       # Local vs API routing
│   │   ├── LocalCommandHandler.swift # Fast path for simple commands
│   │   ├── ClaudeAPIClient.swift     # API calls with vision
│   │   ├── ActionParser.swift        # Parse JSON response to actions
│   │   └── VerificationLoop.swift    # Post-action verification
│   ├── Execution/
│   │   ├── ActionExecutor.swift      # CGEvent-based input synthesis
│   │   ├── CoordinateTranslator.swift # Screenshot coords → screen coords
│   │   └── SafetyGuard.swift         # Bounds checking, panic hotkey
│   ├── UI/
│   │   ├── HUDOverlay.swift          # Floating overlay window
│   │   ├── MenubarController.swift   # Status item + menu
│   │   ├── PreferencesWindow.swift   # Settings UI
│   │   └── OnboardingWindow.swift    # First-launch permission setup
│   ├── Models/
│   │   ├── VoxAction.swift           # Action enum + associated data
│   │   ├── ScreenContext.swift       # Window info, cursor, audio state
│   │   ├── CommandResult.swift       # Success/failure/disambiguation
│   │   └── Preferences.swift         # UserDefaults-backed prefs model
│   ├── Utilities/
│   │   ├── Logger.swift              # Action logging
│   │   └── PermissionsChecker.swift  # Verify AX, screen, mic access
│   └── Resources/
│       ├── Assets.xcassets
│       ├── whisper-models/           # Bundled or downloaded on first run
│       └── SystemPrompt.txt          # Claude system prompt (editable)
├── VoxTests/
│   ├── CommandRouterTests.swift
│   ├── ActionParserTests.swift
│   ├── CoordinateTranslatorTests.swift
│   └── LocalCommandHandlerTests.swift
├── README.md
└── LICENSE
```

## Dependencies

- **whisper.cpp** — Local speech-to-text. Use the Swift package or compile as a static library. Alternatively, use `mlx-whisper` if targeting Apple Silicon only.
- **No other external dependencies.** The app should use only Apple frameworks (`AVFoundation`, `CoreGraphics`, `Quartz`, `AppKit`, `Foundation`) plus `whisper.cpp`. The Claude API client is a simple HTTP client using `URLSession` — no SDK needed.

## Build & Run

```bash
# Clone
git clone <repo>
cd Vox

# Download Whisper model (run once)
./scripts/download-model.sh large-v3-turbo

# Build
xcodebuild -scheme Vox -configuration Release

# Or open in Xcode
open Vox.xcodeproj
```

**First run:**
1. App appears in menubar
2. Onboarding window guides through permissions (Accessibility, Screen Recording, Microphone)
3. User enters Anthropic API key
4. Whisper model downloads if not present
5. User presses hotkey, speaks first command

## Key Design Decisions

**Why cursor control instead of AppleScript/Accessibility API actions?** Universality. Cursor control works with every app, every UI, every web page. AppleScript support is inconsistent across apps. The Accessibility API is powerful but many apps implement it poorly or not at all. Claude's vision capabilities are good enough to identify UI elements from screenshots and click them accurately.

**Why local Whisper instead of a cloud STT service?** Privacy (audio never leaves the machine), latency (no network round-trip for transcription), and offline resilience. On Apple Silicon, whisper.cpp with the large-v3-turbo model transcribes faster than real-time.

**Why Claude specifically?** Claude's vision capabilities are strong for UI element identification. The structured JSON response format is reliable. The computer use training means Claude already understands concepts like "click the red close button" or "the volume slider is at the bottom of the video player." Sonnet provides the best balance of accuracy and speed for this use case.

**Why a hybrid local/API routing approach?** Simple commands like "open Spotify" or "volume up" don't need a 2-second API round-trip. The local fast path handles these instantly. The API is reserved for commands that genuinely need screen understanding.

## Future Enhancements

- **Named layouts:** "coding setup" → saves and restores window arrangements
- **Macros:** "start my day" → runs a sequence of commands
- **Context memory:** "put it back" → undo last window move by remembering previous state
- **Multi-display awareness:** "move this to the other screen"
- **Local LLM backend:** Run a local multimodal model for fully offline operation
- **Learn from corrections:** If the user says "no, not that one, the other one," use that feedback to improve future disambiguation
- **Browser extension (optional):** For richer tab metadata and in-page control when cursor-based interaction isn't precise enough

## License

MIT

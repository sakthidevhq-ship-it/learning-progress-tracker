title:: Android AppFunctions (androidx.appfunctions)
type:: docs
state:: collected
source:: https://developer.android.com/jetpack/androidx/releases/appfunctions
ingested:: [[2026-12-16]]
note:: Came up while designing Pochi, the in-app agent SDK: Android's on-device MCP, where an app declares Kotlin functions so Gemini (or our agent) can act without seeing the screen
domain:: [[ML/Agents]]
topic:: [[Agentic Systems]]
complexity:: intermediate
size:: medium
concepts:: [[Tool Use]], [[Agent Architecture]], [[On-Device Agents]], [[Model Context Protocol]]
prerequisites:: [[Tool Use]], [[Kotlin and Android app basics]]

## Summary
Jetpack library (1.0 stable, Dec 2026) that lets an Android app expose its own functions to AI assistants such as Gemini, which discover and run them on the device without seeing or tapping the screen. The app annotates Kotlin functions, a KSP compiler generates the schema and service, Android indexes them at install, and an approved assistant executes them with typed inputs and outputs. Effectively an on-device MCP.

## Key Takeaways
- Developers mark functions with @AppFunctionDeclaration; the KDoc becomes the description the model reads, and parameters and return types become the schema
- App-level instructions live in app metadata (renamed from description to instructions to match MCP naming); function descriptions should say only what the function does
- @AppFunctionBehaviorHints (1.1 alpha) mark read-only, destructive, idempotent or open-world functions, matching MCP tool annotations; they are advisory to the caller
- Functions can be enabled or disabled at runtime and registered only while a screen is open, so the agent's tool list follows app state
- Only system-approved assistants hold the permission to execute other apps' functions; an app can search its own functions, which is what makes reusing the same declarations for a third-party in-app agent plausible
- Typed errors and value constraints let the agent recover or ask the user instead of guessing

## Learnings
- 2026-12-16 · A mobile SDK is a library compiled into the customer's app (an AAR from Maven on Android, an XCFramework via Swift Package Manager on iOS; Flutter and React Native wrap both), running in the app's process with the app's permissions. So we can't push SDK updates to users: a new version arrives only when the customer ships an app release, and old versions linger for months. And no long-lived API key should live inside it; the customer's backend should hand it short-lived tokens.
- 2026-12-16 · An in-app agent can reach into an app at different depths: details the app chooses to share, declared actions (AppFunctions on Android, WebMCP tools in a web view), the indexed DOM, the native view tree, or screenshots with OCR. The deep ones need no developer work but see everything and break more; the shallow ones need declared actions but are exact and safe. AppFunctions is Android's on-device MCP: the KDoc becomes the description, app-level instructions go in metadata, Gemini calls functions by name, and the screen is never shown.
- 2026-12-17 · Building the Nivesh demo showed where the work lands in each mode: Light needs about 340 lines of app code (six actions with handlers plus what each screen shares), AppFunctions about 290 (six annotated Kotlin functions and a navigator), and Heavy only one-line view changes (IDs, a label), but Heavy costs about twice the model calls and gives less control over what the agent sees. On our emulator Android never indexed the AppFunctions, so the demo read them from a list built into the app. Paytm's build sits near Light: screens report their state by hand, the agent uses five generic verbs on named targets, and a feed of the user's own actions goes to the agent.
- 2026-12-17 · Heavy mode (the SDK reads the screen and taps by itself) works on other platforms in different ways: React Native draws real native views, so the Android view walker already sees them; iOS has no public API to fake a touch, so the SDK must act through accessibility (accessibilityActivate, sendActions), and SwiftUI controls only show up in the accessibility tree; Flutter draws everything into one view, so the SDK has to read Flutter's semantics tree from Dart. The agent server and messages stay the same everywhere.
- 2026-12-18 · Why brands still need an in-app agent when phones ship their own: my customer is the brand, not the end user, and Gemini or Siri finishing a task at OS level kills the brand's ads, upsells and conversion path. Brands can't opt out of Gemini screen automation (the user decides per app), but apps reached as Connected Apps through AppFunctions aren't screen-driven, so supporting AppFunctions is the brand's way to control Gemini, not a gift to it. Play's AppFunctions policy (from 14 Apr 2027) bars returning hidden prompts to Gemini, so upsells stay in the brand's own agent. The SDK should declare each action once and let the brand choose per action who may call it: our agent only, or Gemini and Siri too.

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

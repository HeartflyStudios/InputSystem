# Input System for Unity (community fork)

> [!IMPORTANT]
> This is an unofficial, community-maintained fork of [Unity's Input System package](https://github.com/Unity-Technologies/InputSystem). It is not affiliated with or supported by Unity Technologies.

Starting with Unity 6.7, Unity develops the Input System in an internal repository. The public repository is in maintenance mode, receives only critical fixes, and no longer accepts outside pull requests. This fork is a place to fix bugs for developers staying on earlier versions, mainly Unity 6.3 LTS.

## What's different from Unity's version

Based on Input System **1.20.3**. There are no changes to the package itself yet, only to the development project, which now uses Unity 6.3 LTS.

<!-- List fixes here as they land, with Unity's issue ID so people can find them by searching:
| Issue | Fix | Since |
|---|---|---|
| [UUM-000000](https://issuetracker.unity3d.com/...) | What was broken and what happens now | 1.20.3-hfs.1 |
-->

## Installing this fork

In Unity, open **Window > Package Manager**, select **+ > Install package from git URL**, and enter:

```
https://github.com/HeartflyStudios/InputSystem.git?path=/Packages/com.unity.inputsystem#main
```

You need [Git](https://git-scm.com/) installed. This replaces Unity's version of the package in your project. To go back, install `com.unity.inputsystem` by name from the Package Manager.

`main` can change over time. To stay on an exact version, replace `main` in the URL with a commit hash.

The package's minimum version is Unity 6000.0. This fork is developed and tested on Unity 6.3 LTS, and hasn't been tested on Unity 6.7 or later.

## Branches

| Branch | Purpose |
|---|---|
| `main` | Tested changes. Install from here. |
| `dev` | Work in progress. |
| `develop` | Unmodified copy of Unity's `develop` branch. |

---

The rest of this README comes from Unity's original, with details updated for this fork.

## About the Input System

The Unity Input System package is an extension package to the [Unity Platform](https://unity.com/products/unity-platform) which provides a system to configure game actions and access input devices to interact with Unity content. It is intended to be a more powerful, flexible, and configurable replacement to [Unity Input API](https://docs.unity3d.com/ScriptReference/Input.html) (the `UnityEngine.Input` class).

## Prerequisites

The package requires Unity 6000.0 or newer. To work on this repository, use the editor version in [ProjectVersion.txt](ProjectSettings/ProjectVersion.txt). The recommended way of installing Unity is via [Unity Hub](https://unity3d.com/get-unity/download).

## Getting Started

For instructions on how to get started using the Input System within Unity see [Input System Manual - Installation](https://docs.unity3d.com/Packages/com.unity.inputsystem@latest/index.html?subfolder=/manual/Installation.html).

Tutorials on how to use the Input System are available as part of:
- [Unity Learn - Using the Input System in Unity](https://learn.unity.com/project/using-the-input-system-in-unity) - Video tutorials on how to use the Input System in Unity.
- [Warriors Demo Project](https://github.com/UnityTechnologies/InputSystem_Warriors) - A demo project illustrating a wide range of tools and features in the Input System, including local multi-player using different input methods.
- Example projects part of this repository:
    - [Custom Composite](Assets/Samples/CustomComposite) - Shows how to implement and register a custom `InputBindingComposite`.
    - [Custom Device](Assets/Samples/CustomDevice) - Demonstrates how to add and author a custom device.
    - [Custom Device Usages](Assets/Samples/CustomDeviceUsages) - An example of how to tag devices with custom "usages" and how to bind actions specifically to devices with only those usages.
    - [Gamepad Mouse Cursor](Assets/Samples/GamepadMouseCursor) - An example of UI pointer navigation driven from gamepad input.
    - [In-game Hints](Assets/Samples/InGameHints) - Illustrates how to display text in the UI that involves action bindings as well as object interaction.
    - [Input Recorder](Assets/Samples/InputRecorder) - Demonstrates how to use [`InputEventTrace`](https://docs.unity3d.com/Packages/com.unity.inputsystem@latest/index.html?subfolder=/api/UnityEngine.InputSystem.LowLevel.InputEventTrace.html) and [`InputRecorder`](./InputRecorder.cs).
    - [On-screen Controls](Assets/Samples/OnScreenControls) - Demonstrates how to set up and use on-screen gamepad-like controls.
    - [Rebinding UI](Assets/Samples/RebindingUI) - Demonstrates how to set up a rebinding UI to reconfigure bindings during run-time.
    - [Simple Demo](Assets/Samples/SimpleDemo) - Shows how to set up a simple character controller using actions, action asset as well as using the `PlayerInput` component.
    - [Simple Multiplayer](Assets/Samples/SimpleMultiplayer) - Demonstrates a basic split-screen local multiplayer setup where players can join by pressing buttons on the supported devices to join the game.
    - [UI vs Game Input](Assets/Samples/UIvsGameInput) - Illustrates how to handle input and resolve ambiguities that arise when overlaying UI elements in the game-view.
    - [Visualizers](Assets/Samples/Visualizers) - Provides various input data visualizations for common devices.

## Recommended way of developing the Input System

1. Clone this repository and switch to the `dev` branch.
2. Open the root folder of the repository in the Unity Editor. This way you have access to tests and samples that are excluded when importing only the package into another Unity project.

During development, run Input System automated tests by selecting `Window > General > Test Runner` to access the Test Runner and select `Run All` for `PlayMode` or `EditMode` tests.

## Contribution & Feedback

Pull requests to this fork are welcome. Branch from `dev`, and when you open the pull request, check that the base repository is `HeartflyStudios/InputSystem` and not Unity's, because GitHub may suggest Unity's by default.

[CONTRIBUTIONS.md](CONTRIBUTIONS.md) is Unity's policy for their repository and doesn't apply to pull requests here.

Report bugs in this fork on its [Issues page](https://github.com/HeartflyStudios/InputSystem/issues), with your Unity version and steps to reproduce the problem.

Please don't report problems caused by this fork to Unity. If a bug also happens in Unity's version of the package, report it to them through the [Unity Bug Reporter](https://unity3d.com/unity/qa/bug-reporting). For general questions, use [Unity Discussions](https://discussions.unity.com/tag/input-system/159343).

## License

Input System © Unity Technologies.

This package is distributed under the [Unity Companion License for Unity-dependent projects](LICENSE.md) license with addition of [third party licenses](Third%20Party%20Notices.md) which applies to the [Assets/Samples/RebindingUI](Assets/Samples/RebindingUI) example project specifically.

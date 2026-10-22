Welcome to the **Celtic Edge Tutorial** wiki.

Celtic Edge Tutorial is a Unity package for building interactive tutorials in any game.

You describe your lessons as data, and the package plays them. Each lesson is a sequence of steps, and a step can:

- **explain** with a speech bubble, a centered window or a narrator;
- **highlight** game elements under a dimmed veil;
- **show the gesture** to make, with an animated hand (tap or drag);
- **restrict the player** to the expected actions;
- **wait** for a button, a game event, a click on a target or a delay.

The package also handles side sequences that interrupt a step to explain a mistake, contextual hints, scripted randomness, scripted opponents and per-profile progress. Lessons are written in a spreadsheet (Excel or Google Sheets) or edited in Unity.

```mermaid
flowchart LR
    CSV["Scenario table<br/>(CSV / assets)"] --> Manager["TutorialManager"]
    Manager -->|"restricts"| Gate["TutorialInputGate"]
    Manager -->|"displays"| UI["TutorialUIController<br/>+ your views"]
    Manager -->|"prepares, commands"| Bridge["Your game bridge"]
    Game["Your game"] -->|"IsAllowed?"| Gate
    Game -->|"Publish(event)"| Bus["TutorialEventBus"]
    Bus -->|"step conditions"| Manager
    Game -.->|"TutorialTarget"| UI
```

## Where to start

| I want to... | Read |
|---|---|
| See it running in two minutes | [Demo Overview](Demo-Overview) |
| Add a tutorial to my game | [Getting Started](Getting-Started), then [Integrating a Game](Integrating-A-Game) |
| Write lessons | [CSV Scenario Format](CSV-Scenario-Format), [Editor Tools](Editor-Tools) |
| Give the tutorial my game's look | [UI System](UI-System), [Implementing UI Interfaces](Implementing-UI-Interfaces), [Default Views Setup](Default-Views-Setup) |
| Understand how it works | [Architecture](Architecture), [Lesson Lifecycle](Lesson-Lifecycle) |
| Contribute to the package | [Coding Conventions](Coding-Conventions), [Testing and CI](Testing-And-CI), [Roadmap and Improvements](Roadmap-And-Improvements) |

## All pages

**Demo**
- [Demo Overview](Demo-Overview): what the demo shows and how to launch it.
- [Demo Walkthrough](Demo-Walkthrough): the demo's scripts and how they use the package.
- [Demo Scenario](Demo-Scenario): the demo's CSV, row by row.

**Using the package**
- [Getting Started](Getting-Started): installation and a first lesson.
- [Integrating a Game](Integrating-A-Game): the hooks your game must provide.
- [CSV Scenario Format](CSV-Scenario-Format): every column and value of the scenario table.
- [Commands](Commands): built-in and game commands run at the start and end of steps.
- [Hints and Interludes](Hints-And-Interludes): side sequences and contextual help.
- [Scripted Randomness and Agents](Scripted-Randomness-And-Agents): identical games and scripted opponents.
- [Progress and Saves](Progress-And-Saves): profiles, unlocking and storage.
- [Editor Tools](Editor-Tools): lesson editor, CSV import, scene setup.

**Display**
- [UI System](UI-System): how steps are displayed.
- [Implementing UI Interfaces](Implementing-UI-Interfaces): write your own popup, pointer or highlight.
- [Default Views Setup](Default-Views-Setup): prefab setup for the provided views.

**Internals**
- [Architecture](Architecture): assemblies, folders and the class index.
- [Lesson Lifecycle](Lesson-Lifecycle): what the manager does, step by step.
- [Core Systems](Core-Systems): input gate, event bus, targets, texts.
- [Data Model](Data-Model): campaigns, lessons, steps and their fields.

**Project**
- [Testing and CI](Testing-And-CI)
- [Coding Conventions](Coding-Conventions)
- [Troubleshooting and FAQ](Troubleshooting-FAQ)
- [Roadmap and Improvements](Roadmap-And-Improvements)

## At a glance

| | |
|---|---|
| Engine | Unity 6 (developed with 6000.2.15f1) |
| Dependencies | uGUI, TextMeshPro |
| Runtime assembly | `CelticEdge.Tutorial` |
| Package folder | `Tutorial/Assets/CelticEdge/Package/Tutorial/` |
| Menus | *Tools > CelticEdge > Tutorial* |

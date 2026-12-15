<div align="center">
  <h1>TaskTracker</h1>
  <p><strong>⏰ Schedule tasks in a Java console and get reminders on your desktop.</strong></p>
  <p>
    <a href="#run-locally">🚀 Run locally</a> ·
    <a href="#code-map">🗂️ Code map</a> ·
    <a href="#persistence">💾 Persistence</a> ·
    <a href="https://github.com/Sunagatov/TaskTracker/issues">🐛 Issues</a>
  </p>
  <p>
    <a href="src/Main.java"><img alt="Java" src="https://img.shields.io/badge/Java-B45309?style=flat-square"></a>
    <a href="src/subscribers/PopupNotifier.java"><img alt="Swing" src="https://img.shields.io/badge/Swing-245CA6?style=flat-square"></a>
  </p>
  <p>
    <a href="https://github.com/Sunagatov/TaskTracker/releases/latest"><img src="https://img.shields.io/github/v/release/Sunagatov/TaskTracker?style=flat-square&amp;logo=github&amp;label=Release" alt="Latest release"></a>
  </p>
  <p>
    <a href="https://buymeacoffee.com/lucky_1uck">
      <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
    </a>
  </p>
</div>

> 🕰️ **2016 project.** The instructions use the original toolchain. Use an isolated local environment.

<a name="release-files"></a>

## 📦 Release downloads

[Download the JAR](https://github.com/Sunagatov/TaskTracker/releases/download/v2026.12.15/TaskTracker-2026.12.15.jar) · [Release notes](https://github.com/Sunagatov/TaskTracker/releases/latest) · [SHA256SUMS](https://github.com/Sunagatov/TaskTracker/releases/download/v2026.12.15/SHA256SUMS)

Run `java -jar TaskTracker-2026.12.15.jar` on Java 8 with a desktop session. The reminder timer now stops when the console exits. The `create`, `show` and `exit` sequence passed. The legacy load command expects a machine-specific path.

## 🗓️ Try a reminder

After starting the console, choose `create`, then `add`. Give the task a short name such as *Stretch*, enter a start time a few minutes from now and set a later end time. Use `show` to check the entry and leave the console open.

Follow [the console commands](src/Main.java) into [the journal](src/tracker/impl/Journal.java) and [the Swing notifier](src/subscribers/PopupNotifier.java). Start with a new journal because `load` uses a machine-specific path.

## What it does

- Create a journal and add tasks with a name, description, start time and end time.
- List tasks or delete them by matching their names.
- Notify journal subscribers; the console entry point registers the Swing popup notifier.

## Run locally

Use a JDK with Java 8 support or newer and a desktop session for Swing notifications.
There is no Maven or Gradle build; compile directly from the repository root:

```bash
javac -encoding UTF-8 -d out -sourcepath src src/Main.java
java -cp out Main
```

Choose `create`, then use `add`, `show`, `delete` or `exit`. Dates use
`dd.MM.yyyy HH:mm:ss`, for example `20.12.2030 13:40:20`.

## Code map

| Location | Responsibility |
| --- | --- |
| [Main.java](src/Main.java) | Interactive console flow |
| [tracker/api](src/tracker/api) | Tasks, periods, journals and subscriber contracts |
| [tracker/impl](src/tracker/impl) | Journal and task management |
| [subscribers](src/subscribers) | Popup, file and browser notification implementations |

## Persistence

This is an early desktop exercise. The `load` command uses a machine-specific
path in `Main.java`, and saving on exit is commented out. Use `create` to try the
current console flow; adapt persistence before relying on it to retain tasks.

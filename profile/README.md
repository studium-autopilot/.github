# Studium Autopilot

Die App fürs Studium an der Universität Tübingen — mit Modulhandbüchern und Prüfungsordnungen für über 50 Studiengänge
aus 16 Fachbereichen (Bachelor, Master, Lehramt, Nebenfach) sowie Unterstützung für alle weiteren Studiengänge der Uni
Tübingen: Unterlagen aus ILIAS, Fristen, Prüfungen und Stundenplan, Noten und ECTS, Karteikarten, Mensa und Uni-Mail an
einem Ort.

<a href="https://apps.apple.com/de/app/studium-autopilot/id6833452900"><img src="https://img.shields.io/badge/App_Store-iPhone_·_iPad_·_Mac-2763bd?logo=apple&logoColor=white" alt="Im App Store: iPhone, iPad, Mac"></a>
<a href="https://apps.microsoft.com/detail/9N57V0SJNNWD"><img src="https://img.shields.io/badge/Microsoft_Store-Windows-2763bd?logo=windows&logoColor=white" alt="Im Microsoft Store: Windows"></a>

| Repo | Was |
|---|---|
| [**app**](https://github.com/studium-autopilot/app) | Die App: ein TypeScript-Monorepo für iPhone, iPad, Android und Windows (Expo, Electron, Swift, Kotlin) samt MCP-Server und E2E-Sync-Relay |
| [**ecoba-daten**](https://github.com/studium-autopilot/ecoba-daten) | Zentrale Termine, Fristen und Semesterdaten als JSON, stündlich aus öffentlichen Uni-Quellen abgeglichen und geprüft |
| [**studium-autopilot.github.io**](https://studium-autopilot.github.io) | Die Website: Startseite, Hilfe und Datenschutzerklärung |
| [**ecoba**](https://github.com/studium-autopilot/ecoba) | Der Vorgänger: eine Obsidian-Vorlage mit eigenem Plugin für das B.Sc. Economics and Business Administration (durch die App ersetzt) |

Kein offizielles Angebot der Universität Tübingen.

---

**English:** The study app for the University of Tübingen — bundling 50+ programmes across 16 departments (plus every
other Tübingen programme) on iPhone, iPad, Mac and Windows, with Android built from the same TypeScript codebase. With
the university login it brings ILIAS course files, the Alma timetable, deadlines, exams, grades, flashcards, Mensa menus
and university mail into one place; public dates come from an hourly AI-assisted pipeline whose results are checked and
published as open JSON. No accounts, no ads, no tracking.
Built by [@pdotwalt](https://github.com/pdotwalt).

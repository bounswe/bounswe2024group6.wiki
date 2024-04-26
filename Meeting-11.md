## 📢 Meeting Information

| 📅 Date | 🕐 Time | ⏲️ Duration | 📍 Context | 👤 Host |
|---|---|---|---|---|
| April 26th, 2024 | 18.30 | 1 hour 30 minutes | Discord | Yunus Emre Özdemir |

## 👤 Attendees
| ❔ | 👤 Member             |
|---|----------------------|
| 🟢 | Anıl Köse            |
| 🟢 | Aras Taşçı           |
| 🟢 | Battal Hazar         |
| 🟢 | Oktay Özel           |
| ⚫️ | Ebru Özçakı          |
| 🟢 | Eymen Esad Çeliktürk |
| 🟢 | Elif Nur Deniz       |
| 🟢 | Yunus Emre Özdemir   |
| 🟢 | Halil Özkan          |
| 🟢 | Kaan Yolcu           |

## 💬 Topics:
* Status of the Use Case, Class and Sequence Diagrams.
* Git Workflow - PR Structure
* Docker structure
* Local development environment setup
* Test database
* Deployment plan
* ping with data route
* Functionality prioritization
* Open issues
* UI component libraries

## 📌 Outcomes:
* We reviewed the current status of diagrams. Decided they can be completed until deadline without a responsibility redistribution.
* We have decided on a Git Workflow. Setup branch will be merged to main and then all teams will have their own separate branches. Feature branches will be created and merged to their respective team branches after completion. Team branches will be merged to main upon review of other teams' members. A basic set of instructions to test the change should be included in the PR.
* Issues should be closed after the respective PR is approved, with reference to that PR.
* Yunus Emre Özdemir presented the current Docker structure and how to setup local development environments.
* Every member will have their own test database with a source controlled known state.
* Cloud deployment will be reviewed in the next general meeting.
* A ping with data route will be created to test frontend-backend-database connection.
* We prioritized functionalities to be implemented: 1. Auth, 2. Profile related, 3. Post related, 4. Feed related, 5. Wikidata related
* We reviewed current open issues.
* Elif Nur Deniz presented a comparison of different UI libraries with information about their React, React Native, TS and Tailwind CSS compatibility, their component richness and their popularity. We chose shadcn/ui (web) and nativecn-ui (mobile) as advised by Elif.

## 🚀 Action Items:
| 🚀 Action             | 👤 Assigned to              | ❗️ Deadline              | Issue              |
|--------------------|------------------------|------------------------|------------------------|
| Enforce Pull Request Reviews Before Merging |  Anıl Köse      | April 27th, 2024 | [Issue](https://github.com/bounswe/bounswe2024group6/issues/85) |
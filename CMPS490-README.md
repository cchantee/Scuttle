# Scuttle — Designed Without a Soul

### A Human–AI Interface Design Comparison

## Project Overview

Scuttle is a mobile budgeting application developed as part of my senior research project, *Designed Without a Soul*.

The purpose of this project is to explore how human involvement in the design process influences the usability, personality, and perceived intentionality of a digital interface.

To investigate this, I developed three versions of the same budgeting application, each following a different design methodology:

1. **Human-Designed:** Design decisions made entirely by me.
2. **AI-Designed:** Design decisions delegated to artificial intelligence.
3. **Human + AI-Designed:** Design decisions made collaboratively between me and artificial intelligence.

All three versions share the same core purpose and participant tasks, allowing the research to focus on differences in interface design rather than differences in application functionality.

For reference, and to serve as a fresh slate for each design... the main branch consists of the base application functions without any UI Design.

## Design Methodology

### 1. Human-Designed Interface

**Branch:** `Chantes_Designed_App`

This interface was designed around my personal understanding of user experience, visual hierarchy, and the emotional qualities of budgeting.

My design decisions emphasized:

- A calm, approachable budgeting experience.
- Coastal-inspired colors, soft typography, and a recurring crab mascot.
- Clear financial information without overwhelming the user.
- Available spending money and paycheck planning as primary information.
- A slightly rounded, structured interface.
- A floating quick-action menu that expands upward.
- Gentle animations and encouraging feedback.

I established the visual direction, layout preferences, interaction patterns, and interface priorities.

Although AI-assisted coding tools were used to help implement the application, the design decisions originated from me.

**Distinction:** AI was used as a development tool, not as the design decision-maker.

### 2. AI-Designed Interface

**Branch:** `AI_Designed_App`

For this version, I intentionally removed myself from the design decision-making process.

Artificial intelligence was responsible for determining the interface's visual presentation, layout, navigation, component styling, and overall user experience.

My involvement was limited to establishing the application's functional requirements, ensuring the implementation worked, and maintaining the necessary conditions for participant testing.

The purpose of this separation was to observe how an AI system approaches interface design without being guided by my personal aesthetic preferences.

### 3. Human + AI-Designed Interface

**Branch:** `AI_And_Me_Designed_App`

This interface represents a collaborative approach to design.

Rather than assigning complete design authority to either myself or artificial intelligence, design decisions were developed through interaction between both.

The collaborative process allowed human preferences and creative direction to be combined with AI-generated suggestions and implementation assistance.

This version was intended to explore whether collaboration could balance human intentionality with the efficiency and capabilities of AI-assisted design.

## Repository and Branch Organization

The project uses Git-based version control with separate branches to preserve the three design conditions.

| Branch | Purpose |
|---|---|
| `main` | Shared project foundation and development infrastructure |
| `Chantes_Designed_App` | Human-designed interface |
| `AI_Designed_App` | AI-designed interface |
| `AI_And_Me_Designed_App` | Collaborative Human + AI interface |

This organization was an intentional methodological decision.

By maintaining separate branches, I could develop each interface independently without unintentionally transferring design choices between conditions.

The branches also preserve the development history of each interface, providing a record of how the different design approaches were implemented.

### Why I Chose Separate Branches

- **Design independence:** Each interface could evolve according to its assigned design methodology.
- **Research consistency:** All three versions could share the same underlying functionality and testing requirements.
- **Version control:** Changes to one interface would not automatically alter another.
- **Development traceability:** Git history provides a record of implementation changes.
- **Testing flexibility:** Each interface could be launched and evaluated independently.

## VS Code Terminal Interface Switcher

One challenge during development was managing three application versions while preparing for participant testing.

Originally, switching between interfaces would have required manually changing Git branches and restarting the development environment.

To simplify this process, I implemented a terminal-based interface launcher.

### Running the Interface Switcher

From the Scuttle project directory in the VS Code terminal, run:

```bash
npm run test:interface
```

The launcher presents three interface options:

```text
Scuttle — Interface Selector

1. Human-Designed
2. AI-Designed
3. Human + AI-Designed

Select an interface:
```

Entering the corresponding number launches the selected version of Scuttle.

### How It Works

The launcher uses the project's configured interface environments to select and start the requested application.

The development setup uses Git worktrees to maintain separate working copies of the interface branches.

This allows each design condition to retain its own source code without requiring repeated manual branch switching in the main working directory.

The launcher then starts the selected React Native / Expo development environment.

### Why I Implemented the Switcher

The interface switcher was created specifically to support the research process.

During user testing, participants were required to interact with all three versions of Scuttle.

The switcher helped:

- Reduce the time needed to transition between interfaces.
- Avoid accidentally launching the wrong design condition.
- Eliminate repeated manual Git branch switching.
- Maintain a more consistent testing environment.
- Make it easier to manage multiple versions from one VS Code workspace.

Importantly, the switcher is a **research and development utility**, not a feature intended for participants within the budgeting application.

## Technology Stack

| Technology | Purpose |
|---|---|
| React Native | Mobile application development |
| Expo | iOS development and testing |
| TypeScript | Application logic and type safety |
| Supabase | Authentication and database services |
| Git / GitLab | Version control and branch management |
| Git Worktrees | Separate development environments |
| Visual Studio Code | Development environment |
| AI Coding Tools | Implementation assistance under condition-specific constraints |

## Research Testing Environment

All three versions of Scuttle were developed to support the same user testing scenario.

Participants interacted with a fictional budgeting persona, Jordan Taylor, a 22-year-old college student managing variable income and everyday expenses.

Each interface was expected to support the same six tasks:

1. Plan an upcoming paycheck.
2. Create a $1,500 Moving savings goal, including $300 in existing cash and a $50 paycheck allocation.
3. Create a new budget category named Friend Outings.
4. Enter and categorize a gas transaction.
5. Adjust the subscription budget and review the change.
6. Switch between weekly and monthly financial views.

Using the same persona and tasks helped maintain consistency between the three design conditions.

The study collected usability observations, task outcomes, interface ratings, and participant feedback to examine how different design processes affected the resulting user experience.

## Design Authorship vs. Code Implementation

A central distinction in this project is the difference between **design authorship** and **code authorship**.

The research does not attempt to compare applications based on whether a human or AI physically wrote every line of code.

Instead, it compares who was responsible for the design decisions that shaped the interface.

For example, AI-assisted implementation of a layout that I independently designed does not make that layout AI-designed.

Likewise, an interface whose visual and interaction decisions were delegated to AI remains part of the AI-designed condition even when human intervention is required for testing or technical troubleshooting.

This distinction is essential to the research methodology because it isolates the role of design intention rather than programming productivity.

## Project Purpose

*Designed Without a Soul* investigates whether the process behind an interface influences how people experience it.

By comparing human-designed, AI-designed, and collaboratively designed versions of the same application, this project examines the relationship between design authorship, usability, and perceived human intention.

The larger question motivating the research is:

**As we continue training technology to replicate human nature, how far is too far?**

---

**Project:** Scuttle — Designed Without a Soul  
**Course:** CMPS 490 — Senior Project  
**Institution:** University of Louisiana at Lafayette  
**Academic Term:** Fall 2026

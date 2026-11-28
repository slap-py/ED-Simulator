# ED Encounter Simulator Executor Handoff

ED Encounter Simulator is a desktop-first website for practicing emergency department decision-making. The player starts with a presenting complaint, gathers evidence, treats the patient, reassesses, and ends the encounter with a working diagnosis and disposition. Treatment can begin while the diagnosis is uncertain or tests are pending.

## Current state

The repository contains the approved product rules, clinical catalogs, three written acceptance scenarios, and a clickable encounter-screen mockup. The mockup uses one fictional patient, a fixed clock display, sample findings, and illustrative action states. The simulator engine, complete library content, and scoring implementation are open work. The main menu is the second UI design pass.

| Reference | What it defines |
|---|---|
| [Design brief](<ED Encounter Simulator Design Brief.md>) | Encounter generation, screen structure, clock and pause rules, clinical record, library, disposition, and scoring. |
| [Diagnosis roster](<ED Encounter Simulator Diagnosis Roster.md>) | 128 conditions across 16 categories, with 16 examples of how one diagnosis can present at three difficulty levels. |
| [Test catalog](<ED Encounter Simulator Test Catalog.md>) | Orderable tests, blood panels and overlapping measurements, imaging protocols, sample collection, bedside ultrasound, and result display. |
| [Medication catalog](<ED Encounter Simulator Medication Catalog.md>) | 17 medication categories, with the route, formulation, dose, review, and administration workflow. |
| [Procedures and supportive care](<ED Encounter Simulator Procedures and Supportive Care.md>) | Seven action categories and rules for bedside procedures, ongoing support, and delegated work. |
| [Acceptance scenarios](<ED Encounter Simulator Acceptance Scenarios.md>) | Three repeatable end-to-end cases and pass conditions for the implementation. |
| [Encounter-screen mockup](ui-design/encounter-screen.html) | The proposed desktop layout and sample interactions. The [README](README.md) has local preview instructions. |

## Patient generation and clinical information

- Generate one active presenting problem per encounter. Relevant chronic conditions, home medications, and allergies can shape the case. A single patient profile drives history, observations, vital signs, and test findings.
- Let the player choose difficulty and optionally filter by clinical category. Difficulty comes from the presentation and decisions it demands. The same condition can generate several presentations, with different histories, findings, and responses to care.
- Start with demographics, reason for arrival, and surface observations. Display available triage vitals with timestamps. Let the player's examination, questions, and orders reveal the rest. Altered patients may give incomplete answers, unconscious patients give no verbal response, and the ability to communicate can change as the case progresses.
- Record each new observation with its simulated time. The monitor distinguishes continuous readings from spot measurements. A lab result describes the patient at collection, with separate collection and result times. Reopening a result shows the recorded finding. Repeat measurements show what changed.

## Clock and action execution

- Use one simulation clock for patient changes, bedside actions, delegated work, and treatment effects. Speeds are **1×, 2×, 5×, and 10×**. The same patient and decisions at the same simulated times should yield the same outcome at any speed.
- Manual pauses, menu browsing, and finding review freeze the timeline with zero scoring penalty. Automatically pause for a critical monitor alarm, significant patient change, new test result, or treatment completion. Selecting an action while paused offers **Stay paused**, **Always stay paused**, **Resume**, and **Always resume**. The plain choices apply once. The **Always** choices save the preference.
- Allow one short bedside action at a time. Multiple delegated tasks run concurrently with bedside work and with one another. Focused bedside ultrasound uses the bedside slot. Formal ultrasound runs as delegated imaging. Spinal or joint fluid orders can wait for the sample. Collection takes the bedside slot, and the lab processes the specimen as delegated work.
- Show ongoing oxygen, ventilation, and IV fluids after setup, with controls to adjust or stop them. Sustained manual work such as CPR or bag-mask ventilation can be handed to a team member. An IV order can wait for access. Treatment effects can begin before a prolonged administration finishes.

## Orders, results, and reference library

- Use the same order catalog across encounters. Expose each test and the applicable choice of region, side, or protocol. Show numeric results with units and applicable reference ranges, a tracing for the diagnostic 12-lead ECG, and a findings report for imaging. The player interprets the evidence and records the working diagnosis.
- Use **Drug → Route and formulation → Dose → Review order**. Show the supported units, documented weight and calculated total for weight-based orders, and the relevant rate or duration fields for infusions. Show injectable concentration at review. Block incomplete or unsupported orders and use information already available to the player for allergy and dose warnings. Track when a medication is ordered, started, and completed. Prolonged infusions can be adjusted or stopped.
- Search the library by condition name, abbreviation, symptom, test, or medication. Conditions, tests, and medications have separate entries. Condition entries cover definition, causes, risk factors, typical and atypical presentations, and evaluation. Cross-link exact terms to the relevant test or medication entry. For example, **serum iron** in the iron-deficiency anemia entry opens the serum iron test entry.
- Opening the library pauses the simulation. Closing it restores the prior clock state. The debrief links directly to relevant library entries.

## Disposition and scoring

Require a working diagnosis for **Discharge**, **Admit** to a ward or ICU, and **Transfer**. Score the quality of the workup, accuracy of the working diagnosis, treatment selection and timing, reassessment, and appropriateness of disposition. Use evidence available at the decision and evidence a player could reasonably have gathered. Clinically sound routes can earn full credit through different actions. Poor care can earn a low score even when the patient improves. The debrief should explain specific good decisions, errors, and their effects on the case.

## UI direction

Use the encounter mockup as the first design reference. The clock, pause reason, library, and disposition controls sit above the work area. Patient details and the vitals monitor sit above **Assess**, **Order tests**, and **Treat**. Keep the bedside slot, delegated tasks, and active support visible beside the action menu. Put the timestamped clinical record below. The mockup demonstrates category switching, the resume prompt, sample lab results, library pause and restore behavior, and an initial disposition form.

## Implementation starting point

1. Build the encounter state, shared clock, action queues, and timestamped record. Keep the starting patient reproducible so the same encounter can be replayed with different decisions or at different speeds.
2. Connect the encounter screen to those rules, including condition-dependent communication, result display, medication forms, and persistent support controls.
3. Implement the three acceptance scenarios end to end. **Gastroenteritis** checks focused care, oral intake, reassessment, and discharge. **Severe hypoglycemia** checks communication, treatment while a lab is pending, specimen timing, deterioration, and speed equivalence. **Asthma** checks two valid administration routes, formulation-specific inputs, and diagnostic scoring.
4. Expand case coverage and library content using the agreed catalogs. Define and clinically review the patient variations, progression and response rules, delays and alert thresholds, medication formulation and dose rules, and scoring criteria used in the simulator. The exact scoring weights, implementation stack, and main-menu layout remain open.

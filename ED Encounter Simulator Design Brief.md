# ED Encounter Simulator

ED Encounter Simulator is a desktop-first website for practicing emergency department patient management. Each encounter starts with a presenting complaint and initial observations. The player decides what to ask, examine, test, and treat, then reassesses the patient and chooses a disposition. Treatment can begin while the diagnosis is still uncertain or tests are pending.

## Case selection

Players choose a difficulty and can filter encounters by clinical category, such as neurological or gastrointestinal. Encounters draw from a broad pool of diagnoses. Difficulty depends on how the individual case presents, so the same diagnosis can appear at more than one difficulty level.

Each encounter presents an individual simulated patient. Patients with the same diagnosis can differ in their history, symptoms, exam findings, vital signs, and test results. Those findings reflect the individual patient and how their condition changes over the encounter. Patients with the same chief complaint may need different evaluations, treatments, and dispositions.

Each generated encounter starts with one active presenting problem. Relevant chronic conditions, home medications, and allergies can affect the presentation and care. The patient's history and findings come from the same generated patient profile. The active problem and response to care drive changes during the encounter.

## Encounter screen

The patient overview shows demographics, the reason for arrival, and initial visible observations. Available triage vitals appear as timestamped measurements. The monitor distinguishes live readings from the most recent spot measurements. Patients can report changes in symptoms or answer questions according to their current condition. Altered patients may give incomplete answers, and unconscious patients give no verbal response. Communication can improve if their condition changes.

The action panel sits below the overview and uses hierarchical menus for **Assess**, **Order tests**, and **Treat**.

### Assess

- **Examine.** Check general appearance, airway, breathing, and circulation. Focused exams are organized by region or system, including head and neck, throat, ears, chest, abdomen, arms, legs, feet, and neurological status. Each button performs a specific action, such as checking pupils, observing chest rise, listening to breath sounds, or palpating the abdomen.
- **Speak to patient.** Choose actual questions and receive conversational answers. Topics include the chief complaint, associated symptoms, symptom history, medical history, medications, allergies, and social history. Symptom questions cover onset, provoking factors, quality, radiation, severity, and timing.
- **Vitals and monitoring.** Take heart rate, blood pressure, respiratory rate, oxygen saturation, and temperature as one basic vitals action. Measure blood glucose, capillary refill, and Glasgow Coma Scale separately. Attach continuous monitoring such as ECG, pulse oximetry, or capnography as appropriate.

### Order tests

Order individual lab tests, imaging, cardiac tests, urinalysis, and other point-of-care tests. Select the body region when applicable for imaging such as X-ray, CT, ultrasound, or MRI. Numeric results show values, units, and reference ranges. A lab result reflects the patient's condition at collection, with separate collection and result times. Imaging and similar tests can return a brief report of findings. The player interprets the results and forms a working diagnosis.

### Treat

Choose from airway and breathing support, circulation and bleeding control, resuscitation, medications, procedures, and supportive care. Individual bedside procedures use the bedside action slot. Ongoing support remains visible with controls to adjust or stop it. Medication orders specify drug, dose, and route. [Procedures and supportive care](<ED Encounter Simulator Procedures and Supportive Care.md>) · [Medication catalog](<ED Encounter Simulator Medication Catalog.md>)

## Clinical record

The timestamped record below the action panel captures assessments, patient feedback, tests, results, and treatments. Players can compare repeated observations and measurements to see how the patient changes over time.

## Reference library

The **Library** button opens a searchable reference during an encounter. Opening it pauses the simulation. Closing it resumes the clock automatically if it was running before the library opened. Any pause that was already active stays in effect.

Search accepts condition names, abbreviations, symptoms, test names, and medication names. The library has separate entries for conditions, tests, and medications. Condition entries include a definition, causes, risk factors, typical and atypical presentations, and a brief overview of evaluation. Relevant terms link directly to the corresponding test or medication entry. For example, **serum iron** in the iron-deficiency anemia entry opens the serum iron test entry.

## Simulation clock and action timing

- One clock governs patient changes, bedside actions, delegated tasks, and treatment effects. It runs continuously when resumed, at **1×, 2×, 5×, or 10×**. The same decisions at the same simulated times produce the same outcome at any speed for a given generated encounter. Players can pause and resume manually. Browsing menus and reviewing findings automatically pause the clock, with manual resume available.
- A critical monitor alarm, significant change in the patient's condition, available test result, or completed treatment automatically pauses the clock. Pausing carries no penalty and freezes patient changes, treatment effects, and pending work.
- Bedside actions are brief, and only one can run at a time. Multiple delegated tasks, such as blood draws, formal imaging, and prolonged medication administration, can run concurrently with each other and with a bedside action. The player can hand sustained manual care to a team member to free the bedside slot. A treatment can begin to affect the patient before administration is complete.
- Selecting an action while paused prompts **Stay paused**, **Always stay paused**, **Resume**, or **Always resume**. The plain choices apply once, and the **Always** choices save a preference for future action selections. Actions selected while staying paused wait until the clock resumes.

## Disposition and debrief

To end an encounter, the player records a working diagnosis and chooses **Discharge**, **Admit** to a ward or ICU, or **Transfer**. Scoring reflects the quality of care across the encounter. It considers whether the player sought and interpreted the right evidence, reached an accurate working diagnosis, treated appropriately and in time, reassessed the patient, and chose a suitable disposition. A poor workup, incorrect diagnosis, or inappropriate treatment lowers the score even when the patient happens to improve. Multiple clinically sound routes can earn full credit. Decisions are judged using the evidence available at the time and the evidence the player could reasonably have gathered.

The debrief explains what went well, which decisions should change, and how those decisions affected the patient. It links directly to relevant condition, test, and medication entries in the library.

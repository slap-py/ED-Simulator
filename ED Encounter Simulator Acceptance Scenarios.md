# ED Encounter Simulator Acceptance Scenarios

Use a reproducible starting patient for each scenario. Replay the same starting patient to isolate changes in actions, timing, or clock speed. These scenarios verify the encounter rules across the clinical record, action panels, clock, library, disposition, and scoring.

## Gastroenteritis with mild dehydration

**Start.** An alert, school-aged patient arrives with vomiting and diarrhea. They can answer questions, and the findings support mild dehydration.

**Run.** Take a focused history, examine the patient, check vitals, and try oral fluids. Open the library while the clock is running, then close it. Reassess after the fluid trial. Discharge once the patient is tolerating fluids and the repeat findings support discharge.

**Pass conditions.**

- The clock freezes while the library is open and resumes when it closes.
- The fluid trial produces a documented result. Repeat findings appear alongside the initial findings.
- A focused workup, appropriate treatment, correct working diagnosis, and appropriate discharge can earn full credit without lab orders.

[SAEM gastroenteritis curriculum](https://www.saem.org/about-saem/academies-interest-groups-affiliates2/cdem/for-students/online-education/peds-em-curriculum/gastroenteritis)

## Severe hypoglycemia with a pending laboratory result

**Start.** An unconscious adult arrives. Bedside glucose is low. A blood specimen is collected before treatment and the chemistry result is still pending.

**Run.** Attempt to speak with the patient, check bedside glucose, treat promptly, and reassess. The patient wakes and can answer questions. Later their glucose drops again, prompting further care and admission. Replay the same decisions at the same simulated times at **1×** and **10×**.

**Pass conditions.**

- The unconscious patient gives no verbal response. They can answer questions after waking.
- The delayed lab shows the pre-treatment glucose and retains the original collection time.
- The later drop triggers an automatic pause. Both clock speeds produce the same events and score at the same simulated times.
- A replay that delays treatment for an unrelated workup and misses the diagnosis scores materially lower.

[ADA hypoglycemia standards](https://diabetesjournals.org/care/article/49/Supplement_1/S132/163927/6-Glycemic-Goals-Hypoglycemia-and-Hyperglycemic)

## Asthma exacerbation with two valid treatment routes

**Start.** An adult with a moderate exacerbation can use an inhaler with a spacer. Use the same starting patient for both runs.

**Run.** Use albuterol by inhaler with spacer in one run and by nebulizer in the other. In both runs, reassess the response and choose the disposition supported by the repeat findings.

**Pass conditions.**

- Each formulation presents the appropriate dose fields.
- Both routes can earn full credit when the overall care is sound.
- A replay that uses the same effective treatment but submits an incorrect working diagnosis loses diagnostic credit.
- The debrief explains the difference and links to relevant library entries.

[GINA asthma strategy](https://ginasthma.org/wp-content/uploads/2026/05/GINA-2026-Strategy-Report-WMS.pdf)

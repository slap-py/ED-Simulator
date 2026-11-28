# ED Encounter Simulator Medication Catalog

Medications are grouped by clinical task. A medication can appear in multiple categories while sharing one library entry and one medication history. Individual orders record the formulation and route used.

## Medication roster

| Category | Medications |
|---|---|
| **Pain, fever, and local anesthesia** | Acetaminophen, ibuprofen, ketorolac, morphine, fentanyl, lidocaine. |
| **Nausea and migraine** | Ondansetron, metoclopramide, prochlorperazine. |
| **Breathing and airway inflammation** | Albuterol, ipratropium, dexamethasone, prednisone, methylprednisolone, nebulized epinephrine. |
| **Allergy and anaphylaxis** | Epinephrine, cetirizine, diphenhydramine. |
| **Cardiac rhythm and resuscitation** | Adenosine, amiodarone, atropine, diltiazem, metoprolol, epinephrine. |
| **Blood pressure, shock, and heart failure** | Norepinephrine, epinephrine, vasopressin, nitroglycerin, labetalol, nicardipine, furosemide. |
| **Antiplatelets and anticoagulants** | Aspirin, clopidogrel, unfractionated heparin, enoxaparin, apixaban. |
| **Thrombolysis, bleeding, and reversal** | Alteplase, tenecteplase, tranexamic acid, vitamin K, four-factor prothrombin complex concentrate, protamine. |
| **Antibiotics** | Amoxicillin, amoxicillin–clavulanate, cephalexin, doxycycline, azithromycin, trimethoprim–sulfamethoxazole, nitrofurantoin, cefazolin, ceftriaxone, cefepime, vancomycin, metronidazole, piperacillin–tazobactam. |
| **Antivirals** | Oseltamivir, acyclovir. |
| **Glucose, electrolytes, and endocrine** | Dextrose, glucagon, regular insulin, potassium chloride, calcium gluconate, magnesium sulfate, sodium bicarbonate, hypertonic saline, hydrocortisone. |
| **Seizures and withdrawal** | Lorazepam, midazolam, diazepam, levetiracetam, phenobarbital, thiamine. |
| **Acute behavioral symptoms** | Haloperidol, droperidol, olanzapine, midazolam, ketamine. |
| **Procedural sedation and intubation** | Ketamine, propofol, etomidate, rocuronium, succinylcholine. |
| **Antidotes** | Naloxone, N-acetylcysteine. |
| **Obstetric emergencies** | Magnesium sulfate, labetalol, hydralazine, oxytocin. |
| **Eye and ENT** | Proparacaine eye drops, erythromycin eye ointment, ciprofloxacin eye drops, timolol eye drops, acetazolamide, oxymetazoline nasal spray. |

The respiratory, resuscitation, stroke, and agitation groups draw on [GINA's asthma strategy](https://ginasthma.org/wp-content/uploads/2026/05/GINA-2026-Strategy-Report-WMS.pdf), [AHA adult advanced life support](https://cpr.heart.org/en/resuscitation-science/cpr-and-ecc-guidelines/adult-advanced-life-support), the [AHA/ASA stroke guideline](https://professional.heart.org/en/science-news/2026-guideline-for-the-early-management-of-patients-with-acute-ischemic-stroke/top-things-to-know), and [ACEP's severe agitation policy](https://www.acep.org/siteassets/new-pdfs/clinical-policies/severe-agitation-cp.pdf).

## Dose and route selection

The player selects **Drug → Route and formulation → Dose → Review order**. The route and formulation determine which units and administration fields appear.

1. **Choose the route and formulation.** Show the options supported by the simulator's formulary. The review screen displays the concentration for injectable drugs. [FDA guidance on medication strength labeling](https://www.fda.gov/drugs/human-drug-compounding/differences-strength-expression-product-labels-compounders-and-conventional-manufacturers-may-lead)
2. **Enter the dose.** The player sets an amount in the supported units. For a weight-based order, show the documented dosing weight and the calculated total. Timed and continuous infusions show rate and duration fields as applicable. [AHA on pediatric weight-based dosing](https://cpr.heart.org/en/resuscitation-science/cpr-and-ecc-guidelines/systems-of-care)
3. **Review and confirm.** Block incomplete orders and unsupported combinations. Warn about known allergies and concerning doses using information already available to the player. Record clinically questionable orders that can be simulated and explain their consequences in the debrief.
4. **Track administration.** The clinical record distinguishes **Ordered**, **Started**, and **Completed**. A brief administration can use the bedside slot. A prolonged infusion runs as a delegated task and can be adjusted or stopped. An IV order can wait for access before administration starts.

Each supported medication and formulation needs source-backed rules for routes, doses, and effects on the simulated patient.

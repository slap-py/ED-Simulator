# ED Encounter Simulator Test Catalog

The order menu is consistent across encounters. Players choose specific tests based on the information they have gathered, and the simulator returns findings for the individual patient.

## Blood tests

| Group | Orders |
|---|---|
| **Blood count and hemolysis** | Complete blood count (CBC) with differential, reticulocyte count, peripheral blood smear, haptoglobin, and direct antiglobulin test (DAT). |
| **Iron and nutrition** | Serum iron, serum ferritin, iron and total iron-binding capacity (TIBC) panel, vitamin B12, and folate. |
| **Chemistry and electrolytes** | Basic metabolic panel (BMP), comprehensive metabolic panel (CMP), magnesium, phosphorus, ionized calcium, measured serum osmolality, and uric acid. |
| **Liver chemistry** | Hepatic function panel, alanine aminotransferase (ALT), aspartate aminotransferase (AST), alkaline phosphatase (ALP), gamma-glutamyl transferase (GGT), total bilirubin, direct bilirubin, and albumin. |
| **Pancreatic and other enzymes** | Lipase, amylase, total creatine kinase (CK), and lactate dehydrogenase (LDH). |
| **Metabolic and acute illness** | Venous blood gas, arterial blood gas, lactate, and serum beta-hydroxybutyrate. |
| **Endocrine and pregnancy** | Thyroid-stimulating hormone (TSH), free T4, total T3, serum cortisol, hemoglobin A1c, and quantitative serum hCG. |
| **Inflammation and microbiology** | C-reactive protein (CRP), erythrocyte sedimentation rate (ESR), and blood cultures. |
| **Cardiac, clotting, and blood bank** | High-sensitivity troponin, NT-proBNP, D-dimer, PT/INR, aPTT, fibrinogen, and type and screen. |
| **Toxicology** | Acetaminophen level, salicylate level, ethanol level, and carboxyhemoglobin. |

The iron and TIBC panel reports serum iron, TIBC, and calculated transferrin saturation. Ferritin is a separate order. [Mayo Clinic Laboratories iron panel](https://www.mayocliniclabs.com/test-catalog/overview/621385)

Both the CMP and hepatic function panel report ALT, AST, ALP, total bilirubin, albumin, and total protein. The hepatic panel also reports direct bilirubin. GGT is a separate order. When reports share a measurement from the same sample, they display the same result. [MedlinePlus CMP](https://medlineplus.gov/lab-tests/comprehensive-metabolic-panel-cmp/) · [Mayo Clinic Laboratories hepatic panel](https://www.mayocliniclabs.com/test-catalog/overview/113633)

## Other orderable tests

| Menu | Orders |
|---|---|
| **Cardiac** | 12-lead ECG. |
| **Urine, pregnancy, and microbiology** | Urinalysis with microscopy, urine culture, urine pregnancy test, influenza/COVID-19/RSV PCR panel, and rapid strep test. |
| **X-ray** | Chest and injury-region X-rays, with side selection where applicable. |
| **CT and MRI** | Noncontrast head CT, CT angiography of the head and neck, CT pulmonary angiography, CT angiography of the aorta, CT abdomen and pelvis with IV contrast, noncontrast CT abdomen and pelvis, and noncontrast brain MRI. |
| **Formal ultrasound** | Right upper quadrant, pelvic, renal and bladder, appendix, and lower-extremity venous duplex. |
| **Bedside ultrasound** | Focused cardiac scan, focused lung scan, and extended FAST trauma scan. |

The catalog draws on the [SAEM emergency lab curriculum](https://www.saem.org/about-saem/academies-interest-groups-affiliates2/cdem/for-students/online-education/m3-curriculum/group-diagnostic-testing/common-laboratory-studies), the [ACC chest pain pathway](https://www.acc.org/latest-in-cardiology/ten-points-to-remember/2022/10/10/23/15/2022-acc-expert-consensus-on-chest-pain), and ACR imaging criteria for [stroke](https://acsearch.acr.org/docs/3149012/Narrative), [abdominal pain](https://acsearch.acr.org/docs/69357/Narrative/), and [suspected pulmonary embolism](https://acsearch.acr.org/docs/69404/narrative/).

## Targeted additions

- **Eye assessment.** Fluorescein staining and intraocular pressure measurement as targeted bedside actions.
- **Spinal and joint fluid.** Cerebrospinal fluid and joint fluid studies for cases such as meningitis and septic arthritis. These orders can be placed before collection and wait for the specimen. Lumbar puncture or joint aspiration uses the bedside slot, then lab processing runs as a delegated task. [Specimen collection workflow](<ED Encounter Simulator Procedures and Supportive Care.md#specimen-collection-and-processing>)

## Bedside actions and delegated orders

A focused bedside ultrasound scan occupies the player's single bedside action slot. Formal ultrasound runs as a delegated order and can progress alongside a bedside action. [SAEM bedside ultrasound curriculum](https://www.saem.org/about-saem/academies-interest-groups-affiliates2/cdem/for-students/online-education/m3-curriculum/bedside-ultrasonagraphy/introduction-to-bedside-ultrasound)

The diagnostic 12-lead ECG lives in the order menu. Continuous ECG lives under **Monitoring**, and finger-stick glucose lives under **Assess → Vitals**.

## Result display

- **Labs** show values, units, and reference ranges where applicable, plus collection and result times. Results reflect the patient's condition at collection. Repeat results appear alongside earlier values for comparison.
- **12-lead ECG** returns a tracing and basic measurements.
- **Imaging** returns a brief report of findings. For example, a chest X-ray report can describe a right lower-lobe opacity for the player to interpret in context.

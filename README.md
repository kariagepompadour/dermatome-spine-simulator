# Dermatome Spine Simulator — Spine Level, Nerve Root & Dermatome Teaching Tool

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Web%20Browser-green)
![Language](https://img.shields.io/badge/Language-English%20%2F%20Japanese-orange)

<table>
<tr>
<td valign="top" width="480">

日本語版: [README.ja.md](README.ja.md)

An interactive, browser-based teaching tool that links **the spine, the nerve roots and the skin**. Even without a diagnosis, tap where it hurts or feels numb on the body map to see possible causes and the urgent conditions to rule out first. When looking up a diagnosis, tap a dermatome, a root button or a level on the spine schematic (or, in radiculopathy mode, an ISNCSCI sensory key point), and all three views update together with the key sensory area, key muscles, reflexes, tests, red flags and look-alike conditions.

It covers all 26 nerve roots from C1 to S1 plus the S2–S5 saddle area, and lets you compare single-root radiculopathy, myelopathy with a sensory level, cauda equina syndrome, peripheral entrapment and combined cases on one screen. A **STEP 0** bar at the top lists the emergencies to rule out before using the local map (stroke/TIA, cauda equina, sudden chest/back pain, acute myelopathy, rapidly progressive polyneuropathy), and shows what to do immediately, right under the bar.

**Live demo:** https://kariagepompadour.github.io/dermatome-spine-simulator/

**Recommended:** works on PC, tablet and phone. On phones the layout is body map → findings → spine, and emergency actions appear right under the STEP 0 buttons (checked at 390 px width; display may vary with device, text size and zoom).

**Bug reports & feedback:** use the "📮 Report a bug" button in the app, or [this form](https://docs.google.com/forms/d/e/1FAIpQLSeFubPbCMs8x3hFxMKXE5KsN56Ke3uGzG4L-SAMbI5nE-nPog/viewform) (we cannot promise individual replies)

</td>
<td valign="top" width="320">

<img src="poster_en.png" width="320" alt="Dermatome Spine Simulator poster (EN)">

</td>
</tr>
</table>

> **⚠️ Medical Disclaimer**
> This software is an educational schematic for healthcare professionals only. It is not intended for diagnosis or to guide the treatment of individual patients. Dermatome boundaries differ between published maps, overlap with their neighbours and vary between individuals; the colour boundaries in the app are schematic. Emergencies must be managed according to your local emergency pathways.

---

## Key Features

1. **STEP 0: emergencies first**
   - Six entry points: sudden focal symptoms (stroke/TIA — also without facial involvement), cauda equina syndrome, sudden chest/back/epigastric pain (ACS, aortic dissection, PE), acute or rapidly progressive myelopathy, rapidly progressive polyneuropathy (GBS etc.), and chronic glove-and-stocking polyneuropathy.
   - The immediate action ("activate the stroke pathway", "immediate emergency assessment and MRI", "12-lead ECG") is shown directly under the STEP tabs, whichever tab is open. STEP 0 (rule out emergencies) and STEP 1 (choose the likely lesion site) are tabs; STEP 0 is open when the app starts. The stroke card can switch between three examples: face + arm + leg, a sudden numb/weak hand without facial symptoms, and cheiro-oral syndrome.
2. **STEP 1: not sure of the diagnosis (🔍 start from symptoms)**
   - **The first screen is just this:** STEP 0 (rule out emergencies) and "Tap where it hurts or feels numb" on the body map. No diagnosis needed to start.
   - Tapping a place lists what can cause symptoms there, grouped as "rule out first (urgent)", "root and nerve candidates", "think of another cause when…" and "also consider joints, muscles and tendons". For example, the thumb brings up carpal tunnel and C6; the chest brings up ACS and aortic dissection first, then thoracic roots and herpes zoster; the calf adds a deep vein thrombosis warning.
   - In this mode the body map is plain, without dermatome colors or labels. After a tap, only the top candidate's area is shaded and named in words (e.g., "sensory area of the median nerve (carpal tunnel)"); "Show on map" switches the shaded area so you can compare its shape with the numbness. The spine schematic stays hidden until you pick a root candidate with "Show on map", and then it shows the level conditionally ("if the cause is this root"), because the dermatome name and the level of the spinal problem do not always match.
   - Limb places are entered as numbness (reduced sensation), and you can tap as many as you like. Tapping both sides points to polyneuropathy or a cord lesion first. Adding findings below narrows the candidates.
   - Mark strength (about a dozen muscles per limb), sensation, tendon reflexes and provocative tests (Spurling, Tinel at the wrist and elbow, straight leg raise) as normal/reduced or negative/positive, and the app ranks root, plexus and peripheral nerve candidates by fit. Normal findings help narrow the list too.
   - Each candidate shows the findings it explains, the findings that do not fit and a tip for telling it apart, and the app lists the next findings that would separate the top candidates (e.g., foot inversion and hip abduction to separate L5 from peroneal palsy in foot drop).
   - One-tap examples such as "Foot drop: L5 or peroneal?". Checking a red flag (saddle sensory loss, brisk reflexes, etc.) shows a warning and where to go before the candidates.
   - Start from an everyday complaint ("cannot reach a high shelf", "hard to open a bottle cap", "slippers fall off", "unsteady in the dark"): the app names the likely sites and marks the findings to check with ★ (nothing is entered automatically).
   - Patterns that a single root or nerve does not explain are flagged too: symmetric proximal weakness with normal sensation (muscle or neuromuscular junction), whole-limb symptoms that follow no dermatome (central lesion), and the Lhermitte sign (cervical cord).
   - A simple teaching model that weights each finding as typical, possible or spared for each candidate.
3. **STEP 1: practice quiz (🧩 18 questions)**
   - A plain body map shows where the symptoms are, with a short case vignette; pick the cause from four options. The classic patterns from neuroanatomy and neurological examination textbooks are rebuilt with this app's figures.
   - Carpal tunnel, cubital tunnel, radial nerve palsy, C6/L5/S1 radiculopathy, common peroneal palsy, meralgia paresthetica, polyneuropathy, transverse thoracic cord lesion, Brown-Séquard syndrome, syringomyelia, dorsal column disease, anterior spinal artery syndrome, cauda equina, Guillain-Barré syndrome, ALS and cheiro-oral syndrome.
   - Each answer shows the explanation and a button to the condition's card; cord syndromes also show the cord cross-section after you answer.
4. **STEP 1: look up by diagnosis (📖 four groups)**
   - Radiculopathy (C1–S1, right / left / both).
   - Myelopathy and cauda equina: C3/4, C5/6–6/7, sensory levels T4/T6/T10, cauda equina, plus traumatic central cord syndrome, syringomyelia, Brown-Séquard, anterior spinal artery syndrome, dorsal column syndrome (e.g., B12 deficiency) and conus medullaris. Partial cord syndromes are colored by modality (pain/temperature vs vibration/position), and a cord cross-section schematic shows which tracts are involved.
   - Peripheral and focal lesions: carpal tunnel, cubital tunnel, Guyon’s canal, radial nerve palsy, lower brachial plexus (thoracic outlet, Pancoast), neuralgic amyotrophy, femoral neuropathy, common peroneal, tarsal tunnel, meralgia paresthetica, greater occipital neuralgia, ACNES, herpes zoster, iliohypogastric/ilioinguinal.
   - Combined and look-alike cases: cervical radiculopathy + carpal tunnel, diabetic neuropathy + lumbar stenosis, diabetic lumbosacral radiculoplexus neuropathy, neurogenic vs vascular claudication, mononeuritis multiplex, and access-limb ischemia in dialysis patients (steal syndrome, ischemic monomelic neuropathy).
   - Each mode remembers its own side setting; cases that are bilateral or have a defined side lock the side buttons.
5. **Body map built on the ISNCSCI key points**
   - Front and back figures with C2–S5, including the S2 strip on the posterior thigh and the S3–S5 saddle area. Green dots mark the ISNCSCI sensory key points; in radiculopathy mode, tapping a dot selects that segment (other modes suggest related conditions). In symptom mode the dots are hidden and the map is used for tapping places.
   - The sensory key points are provided as an educational reference based on ISNCSCI. This simulator does not perform a formal ISNCSCI examination, assign an AIS grade, or establish a diagnosis of radiculopathy.
   - Insets for the hand (palmar), the foot (dorsum and sole) and the saddle area, which light up with the selection (e.g. the sole for tarsal tunnel, the perineum for cauda equina).
6. **Spine schematic with exiting and traversing roots**
   - Vertebrae, discs and foramina are drawn in order, with each root at the level where it leaves the canal (C1–C7 above their vertebra, C8 at C7/T1, T1–L5 below their vertebra).
   - Tapping a disc selects the root that disc typically affects; tapping a root label selects that root. The lumbar herniation toggle keeps the disc fixed and switches the root: at L4/5, a posterolateral herniation typically affects L5, whereas a foraminal or far-lateral herniation typically affects L4.
   - For a thoracic sensory level, the spine view does not light a single vertebra. It shades the part of the cord where the lesion could be (at or above that segment, including the cervical cord), because cord segments lie higher than the vertebrae of the same number.
7. **Clinical cards**
   - Sensory area and key point, key muscles, reflexes, tests, pitfalls, a one-tap switch to the main differential diagnosis, and a card on conditions to consider if symptoms are bilateral at that level. Referred visceral pain warnings are shown where they matter (C4, C8/T1, thoracic roots, L1).
8. **Bilingual interface (`JP / EN`)**
   - All screens and clinical text are available in both languages. `?lang=en` or `?lang=ja` in the URL selects the language.

---

## Similar and Complementary Tools

Several educational tools overlap with parts of this project. Each has different strengths, so choose the one that fits your goal.

| Tool | What it offers | Difference from this project |
|---|---|---|
| [Orthoverse — Dermatomes vs Peripheral Nerves](https://orthoverse.org/simulators/dermatome-map/) (web, free) | Compares C2–S4-5 dermatomes and peripheral nerve territories on the same body map, with ASIA sensory key points and root-or-nerve practice questions | Focused on sensory-map comparison, and its root-vs-nerve comparison is more direct than ours. No spine schematic with disc levels and exiting/traversing roots, no cord-syndrome diagrams, no red-flag triage screen |
| [Nerve Whiz](https://apps.apple.com/us/app/nerve-whiz/id380714187) (iOS, free) | Suggests root, plexus or peripheral nerve localizations from weak muscles or areas of sensory loss, with plexus diagrams | A detailed muscle-by-muscle localizer with plexus diagrams. Does not cover myelopathy, disc lesions or red flags |
| [Anatomy 3D: Clinical & Rehab](https://apps.apple.com/us/app/anatomy-3d-clinical-rehab/id6840547473) (iPhone, partly paid) | Links roots, nerves, muscles, reflexes and ASIA key points on a 3D model, with root/plexus/nerve lesion simulation and finding-based localization (Pro) | Covers 3D anatomy, muscles and rehabilitation broadly. This project focuses on quick browser-based localization and red-flag differentiation |
| [Dermatomes (Codev Ltd)](https://apps.apple.com/us/app/id371093098) (iOS) | A zoomable reference map of anterior and posterior dermatomes and cutaneous nerve distributions | A reference map without differential diagnosis or a linked spine schematic |
| [EMSCI ISNCSCI Calculator](https://calculator.emsci.org/), [ISNCSCI Algorithm (Praxis Spinal Cord Institute)](https://praxisinstitute.org/research-care/professional-resources/isncsci-algorithm/) (web) | Calculate neurological level, AIS grade and zones of partial preservation from ISNCSCI examination data (sensory and motor scores, anorectal findings) | Intended for formal spinal cord injury classification. The ISNCSCI sensory key points in this project are anatomical teaching references and do not produce an AIS grade |

This project is not a replacement for a 3D anatomy atlas or an ISNCSCI classification tool. It is a teaching app for one clinical reasoning flow on a single screen: start from where the symptoms are, then think through nerve roots, discs, the spinal cord, peripheral nerves and emergencies.

Tool descriptions are based on publicly available information reviewed in December 2026. Features, platform support and pricing may change.

## Related Educational Tools
- [ECG in Motion (動かしてわかる心電図)](https://github.com/kariagepompadour/ecg-vector-projection)
- [Clearance in Motion](https://github.com/kariagepompadour/hemodialysis-clearance-simulator) ([live demo](https://kariagepompadour.github.io/hemodialysis-clearance-simulator/))
- [TMP in Motion](https://github.com/kariagepompadour/hemodialysis-tmp-simulator) ([live demo](https://kariagepompadour.github.io/hemodialysis-tmp-simulator/))

## References
- Rupp R, Biering-Sørensen F, Burns SP, et al. International Standards for Neurological Classification of Spinal Cord Injury: Revised 2019. *Top Spinal Cord Inj Rehabil.* 2021;27(2):1–22.
- Lee MWL, McPhee RW, Stringer MD. An evidence-based approach to human dermatomes. *Clin Anat.* 2008;21(5):363–373.
- [NICE guideline NG127: Suspected neurological conditions — recognition and referral](https://www.nice.org.uk/guidance/ng127)
- Nakajima H. *The Three-Minute Neurological Examination* (in Japanese). Sogo Igakusha; 2011. (Everyday complaints mapped to lesion sites; patterns of weakness.)
- Goldberg S. *The Four-Minute Neurologic Exam.* MedMaster; 1984.
- Goldberg S. *Clinical Neuroanatomy Made Ridiculously Simple.* 2nd ed. MedMaster.

---

## License & Author
- **License:** MIT License — Copyright (c) 2026 Kariage POMPADOUR Entertainment Corporation
- **Author:** KARIAGEPOMPADOUR

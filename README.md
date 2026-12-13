# Dermatome Spine Simulator — Spine Level, Nerve Root & Dermatome Teaching Tool

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Web%20Browser-green)
![Language](https://img.shields.io/badge/Language-English%20%2F%20Japanese-orange)

<table>
<tr>
<td valign="top" width="480">

日本語版: [README.ja.md](README.ja.md)

An interactive, browser-based teaching tool that links **the spine, the nerve roots and the skin**. Tap a dermatome, a root button or a level on the spine schematic (or, in radiculopathy mode, an ISNCSCI sensory key point), and all three views update together with the key sensory area, key muscles, reflexes, tests, red flags and look-alike conditions.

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
   - The immediate action ("activate the stroke pathway", "immediate emergency assessment and MRI", "12-lead ECG") is shown directly under the bar. The stroke card can switch between three examples: face + arm + leg, a sudden numb/weak hand without facial symptoms, and cheiro-oral syndrome.
2. **Four modes**
   - Radiculopathy (C1–S1, right / left / both).
   - Myelopathy and cauda equina: C3/4, C5/6–6/7, sensory levels T4/T6/T10, cauda equina, plus traumatic central cord syndrome, syringomyelia, Brown-Séquard, anterior spinal artery syndrome, dorsal column syndrome (e.g., B12 deficiency) and conus medullaris. Partial cord syndromes are colored by modality (pain/temperature vs vibration/position).
   - Peripheral and focal lesions: carpal tunnel, cubital tunnel, Guyon’s canal, radial nerve palsy, lower brachial plexus (thoracic outlet, Pancoast), neuralgic amyotrophy, femoral neuropathy, common peroneal, tarsal tunnel, meralgia paresthetica, greater occipital neuralgia, ACNES, herpes zoster, iliohypogastric/ilioinguinal.
   - Combined and look-alike cases: cervical radiculopathy + carpal tunnel, diabetic neuropathy + lumbar stenosis, diabetic lumbosacral radiculoplexus neuropathy, neurogenic vs vascular claudication, mononeuritis multiplex, and access-limb ischemia in dialysis patients (steal syndrome, ischemic monomelic neuropathy).
   - Each mode remembers its own side setting; cases that are bilateral or have a defined side lock the side buttons.
3. **Body map built on the ISNCSCI key points**
   - Front and back figures with C2–S5, including the S2 strip on the posterior thigh and the S3–S5 saddle area. Green dots mark the ISNCSCI sensory key points; in radiculopathy mode, tapping a dot selects that segment (other modes suggest related conditions).
   - The sensory key points are provided as an educational reference based on ISNCSCI. This simulator does not perform a formal ISNCSCI examination, assign an AIS grade, or establish a diagnosis of radiculopathy.
   - Insets for the hand (palmar), the foot (dorsum and sole) and the saddle area, which light up with the selection (e.g. the sole for tarsal tunnel, the perineum for cauda equina).
4. **Spine schematic with exiting and traversing roots**
   - Vertebrae, discs and foramina are drawn in order, with each root at the level where it leaves the canal (C1–C7 above their vertebra, C8 at C7/T1, T1–L5 below their vertebra).
   - Tapping a disc selects the root that disc typically affects; tapping a root label selects that root. The lumbar herniation toggle keeps the disc fixed and switches the root: at L4/5, a posterolateral herniation typically affects L5, whereas a foraminal or far-lateral herniation typically affects L4.
   - For a thoracic sensory level, the spine view does not light a single vertebra. It shades the part of the cord where the lesion could be (at or above that segment, including the cervical cord), because cord segments lie higher than the vertebrae of the same number.
5. **Clinical cards**
   - Sensory area and key point, key muscles, reflexes, tests, pitfalls, a one-tap switch to the main differential diagnosis, and a card on conditions to consider if symptoms are bilateral at that level. Referred visceral pain warnings are shown where they matter (C4, C8/T1, thoracic roots, L1).
6. **Bilingual interface (`JP / EN`)**
   - All screens and clinical text are available in both languages. `?lang=en` or `?lang=ja` in the URL selects the language.

---

## Similar Tools

Related tools with different purposes:

- [Dermatomes (Codev Ltd, iOS)](https://apps.apple.com/us/app/id371093098): a zoomable reference map of anterior and posterior dermatomes and cutaneous nerve distributions.
- [Nerve Whiz (iOS)](https://apps.apple.com/nz/app/nerve-whiz/id380714187): muscle charts and a "muscle localizer" that lists possible root, plexus or nerve localizations from weak muscles.
- [ISNCSCI Algorithm (Praxis Spinal Cord Institute)](https://praxisinstitute.org/research-care/professional-resources/isncsci-algorithm/) and the [EMSCI ISNCSCI calculator](https://ais.emsci.org): calculators that classify spinal cord injury from ISNCSCI examination scores.

As far as we could find, there is no free tool that links a dermatome map, a spine schematic with exiting/traversing roots, and red-flag triage on one screen.

## Related Educational Tools
- [ECG in Motion (動かしてわかる心電図)](https://github.com/kariagepompadour/ecg-vector-projection)
- [Clearance in Motion](https://github.com/kariagepompadour/hemodialysis-clearance-simulator) ([live demo](https://kariagepompadour.github.io/hemodialysis-clearance-simulator/))
- [TMP in Motion](https://github.com/kariagepompadour/hemodialysis-tmp-simulator) ([live demo](https://kariagepompadour.github.io/hemodialysis-tmp-simulator/))

## References
- Rupp R, Biering-Sørensen F, Burns SP, et al. International Standards for Neurological Classification of Spinal Cord Injury: Revised 2019. *Top Spinal Cord Inj Rehabil.* 2021;27(2):1–22.
- Lee MWL, McPhee RW, Stringer MD. An evidence-based approach to human dermatomes. *Clin Anat.* 2008;21(5):363–373.
- [NICE guideline NG127: Suspected neurological conditions — recognition and referral](https://www.nice.org.uk/guidance/ng127)

---

## License & Author
- **License:** MIT License — Copyright (c) 2026 Kariage POMPADOUR Entertainment Corporation
- **Author:** KARIAGEPOMPADOUR

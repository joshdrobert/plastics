# Plastic Surgery

[Open the calculator site](https://joshdrobert.github.io/plastics/). All calculations use the inputs on this page. No account, remote model or server-side computation is required.

## Reproduce the examples

Open index.html, select a measure and choose Try example. Use Start blank before entering new values.

### [Revised Baux score](https://joshdrobert.github.io/plastics/revised-baux-score/)

Summarize burn severity using age, burn extent and inhalation injury.

Age + percent body surface area burned + 17 if inhalation injury is present

Age (years) = 48.0 · Total body surface area burned (%) = 22.0 · Inhalation injury (yes/no) = 1.0 → 87.0 points

The score can exceed 100. Estimating mortality requires a separate model.

[Simplified estimates of the probability of death after burn injuries: extending and updating the baux score.](https://pubmed.ncbi.nlm.nih.gov/20038856/)

[Further reading on PubMed](https://pubmed.ncbi.nlm.nih.gov/24553558/) · Osler et al., revised Baux equation in the abstract

### [Wound area reduction](https://joshdrobert.github.io/plastics/wound-area-reduction/)

Measure the change in open wound area relative to baseline.

100 × (baseline area − current area) ÷ baseline area

Baseline wound area (cm²) = 16.0 · Current wound area (cm²) = 10.0 → 37.5 %

Use the same measurement method at both visits. A negative result means the wound enlarged. Area alone misses depth changes.

[Morphometric Evaluation of Maggot Debridement Therapy on Healing Outcomes in Chronic Wounds](https://pmc.ncbi.nlm.nih.gov/articles/PMC13300952/)

[Further reading on PubMed](https://pubmed.ncbi.nlm.nih.gov/14652419/) · Chronic wound morphometry study, percentage area reduction equation

### [Skin graft take](https://joshdrobert.github.io/plastics/skin-graft-take/)

Calculate the share of a split-thickness graft that appears viable, dry and adherent.

100 × area of graft take ÷ total graft area

Area of graft take (cm²) = 90.0 · Total graft area (cm²) = 96.0 → 93.75 %

Measure both areas at the same scale. The area of take cannot exceed the total graft area. The protocol requires clinical assessment of viability.

[Efficacy and safety of platelet-rich plasma as an adjunct therapy to split thickness skin graft in burn patients with granulating raw wounds: a prospective, randomized, double-blind study-study protocol.](https://pmc.ncbi.nlm.nih.gov/articles/PMC11900483/)

[Further reading on PubMed](https://pubmed.ncbi.nlm.nih.gov/37300857/) · Burn graft trial protocol, graft take definition and planimetry equation

### [60° Z-plasty length gain](https://joshdrobert.github.io/plastics/60-z-plasty-length-gain/)

Estimate the additional length along the original scar axis for an equal-limb 60° Z-plasty.

Approximate gain = 0.75 × original central limb length

Original central limb length (mm) = 24.0 → 18.0 mm

The published 75% gain is a rounded geometric estimate. Tissue constraints can reduce the achieved gain.

[Z-plasty made simple.](https://pmc.ncbi.nlm.nih.gov/articles/PMC3123994/)

[Further reading on PubMed](https://pubmed.ncbi.nlm.nih.gov/12800961/) · Z-Plasty Made Simple, Figure 2 and caption for the 60° design

## Scope of verification

Example arithmetic and browser behavior are software checks. Clinical performance, usability with practicing physicians and effects on patient outcomes have not been established for this implementation.

### [Graft expansion ratio](./graft-expansion/)

Compare the footprint of an expanded mesh with the original sheet area.

Expanded footprint ÷ unexpanded sheet area

[Expansion Limits of Meshed Split-Thickness Skin Grafts](https://pmc.ncbi.nlm.nih.gov/articles/PMC11894795/)

[Further reading on PubMed](https://pubmed.ncbi.nlm.nih.gov/24126474/)

## Additional measures

### [Cranial vault asymmetry](./cvai/)

100 × absolute difference ÷ shorter diagonal

First diagonal (mm): 150.0, Second diagonal (mm): 140.0 → 7.143 %

[Method](https://pmc.ncbi.nlm.nih.gov/articles/PMC7206465/) · [Related study](https://pmc.ncbi.nlm.nih.gov/articles/PMC10205121/)

### [Cephalic index](./cephalic-index/)

100 × maximal width ÷ maximal length

Biparietal diameter (mm): 136.0, Occipitofrontal diameter (mm): 170.0 → 80.0 %

[Method](https://pmc.ncbi.nlm.nih.gov/articles/PMC8494004/) · [Related study](https://pmc.ncbi.nlm.nih.gov/articles/PMC10684009/)

### [Relative arm volume change](./arm-rvc/)

100 × [(affected follow-up × opposite baseline) ÷ (affected baseline × opposite follow-up) − 1]

Affected baseline (mL): 2000.0, Affected follow-up (mL): 2310.0, Opposite baseline (mL): 2000.0, Opposite follow-up (mL): 2100.0 → 10.0 %

[Method](https://pmc.ncbi.nlm.nih.gov/articles/PMC2952286/) · [Related study](https://pmc.ncbi.nlm.nih.gov/articles/PMC13271979/)

### [Weight-adjusted arm change](./arm-wac/)

100 × [(follow-up volume × baseline weight) ÷ (baseline volume × follow-up weight) − 1]

Baseline volume (mL): 2000.0, Follow-up volume (mL): 2310.0, Baseline weight (kg): 60.0, Follow-up weight (kg): 63.0 → 10.0 %

[Method](https://pmc.ncbi.nlm.nih.gov/articles/PMC7882272/) · [Related study](https://pmc.ncbi.nlm.nih.gov/articles/PMC5497342/)

### [Limb segment volume](./limb-frustum/)

Separation × (proximal² + proximal × distal + distal²) ÷ (12π)

Proximal circumference (cm): 24.0, Distal circumference (cm): 22.0, Separation (cm): 4.0 → 168.492 mL

[Method](https://pmc.ncbi.nlm.nih.gov/articles/PMC7016742/) · [Related study](https://pmc.ncbi.nlm.nih.gov/articles/PMC8133335/)

### [Cleft lip height asymmetry](./lip-height/)

100 × absolute difference ÷ unaffected height

Repaired side (mm): 9.0, Unaffected side (mm): 10.0 → 10.0 %

[Method](https://pmc.ncbi.nlm.nih.gov/articles/PMC4708256/) · [Related study](https://pmc.ncbi.nlm.nih.gov/articles/PMC8106071/)

### [Finger total active motion](./finger-tam/)

Sum of active flexion − sum of extension deficits

MCP flexion (°): 85.0, PIP flexion (°): 100.0, DIP flexion (°): 65.0, MCP deficit (°): 5.0, PIP deficit (°): 10.0, DIP deficit (°): 5.0 → 230.0 °

[Method](https://pmc.ncbi.nlm.nih.gov/articles/PMC10935866/) · [Related study](https://pmc.ncbi.nlm.nih.gov/articles/PMC7735541/)

### [Body mass index](./body-mass-index/)

Weight ÷ (height in metres)²

Weight (kg): 81.0, Height (cm): 180.0 → 25.0 kg/m²

[Method](https://pmc.ncbi.nlm.nih.gov/articles/PMC5606431/) · [Related study](https://pmc.ncbi.nlm.nih.gov/articles/PMC10008301/)

### [Mosteller surface area](./mosteller/)

√(height × weight ÷ 3600)

Height (cm): 180.0, Weight (kg): 80.0 → 2.0 m²

[Method](https://pmc.ncbi.nlm.nih.gov/articles/PMC10054496/) · [Related study](https://pmc.ncbi.nlm.nih.gov/articles/PMC9891482/)

### [Total weight loss](./total-weight-loss/)

100 × (initial − current) ÷ initial

Initial weight (kg): 120.0, Current weight (kg): 84.0 → 30.0 %

[Method](https://pmc.ncbi.nlm.nih.gov/articles/PMC11700042/) · [Related study](https://pmc.ncbi.nlm.nih.gov/articles/PMC3744630/)

### [Palpebral fissure height](./fissure-height/)

MRD1 + MRD2

MRD1 (mm): 4.0, MRD2 (mm): 5.0 → 9.0 mm

[Method](https://pmc.ncbi.nlm.nih.gov/articles/PMC9805617/) · [Related study](https://pmc.ncbi.nlm.nih.gov/articles/PMC8376882/)

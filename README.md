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

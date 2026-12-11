# Keyed Standard-Addition Test Cards for Disclosure-Gated Zinc and Folate Assurance

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Life Sciences & Biotechnology](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology)
**Subdomain:** [Biosensors & Bioelectronics](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology&subdomain=biosensors-bioelectronics)

---

### Why We Invented This Technology
Docket: open problem #12696 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
A US$1 paper card quantifies zinc and folic acid in fortified flour at the mill gate using calibrant spikes pre-dried in every detection zone. The spike doses are a per-card secret derived from the serial number. That one secret does three jobs: matrix-matched standard-addition calibration on any phone, concealment of the result until the reading is submitted, and proof that a real assay was run. Because the number can only be obtained by disclosing it, each self-test becomes a committed report. Those reports feed a self-report-discount contract with two-sided blind verification, and a referee laboratory is used only on dispute. A blood-card variant applies the same keyed spikes to folate and B12, with inflammation markers, for district surveillance.

## Background & Prior Work
Mills currently rely on the qualitative iron spot test, portable photometer kits (BioAnalyt iCheck) or laboratory AAS/HPLC. The search found a 2026 qualitative dithizone spot test for zinc in wheat flour and a ferrozine paper iron sensor read by phone (Nu3Px). Folic acid strips are still in development (QuImpact nanobody strip; Aptamer Group/Imperial College strip), and a fluorescence lateral-flow folate-binding-protein assay exists for serum. Built-in standard addition on paper is published (Cal Poly; calibrant-loaded PADs). Result concealment is patented in US11648562B2, which shuffles a real test line among decoy lines and decodes in the cloud, for patient anonymity.

None of these makes the test result a committed, non-selectable report. A visible result lets the user decide whether to report it, so compliance data are biased. Here the concealing element is the calibrant dose itself, not a positional decoy.

## Competitive Landscape & Strategic Edge
BioAnalyt sells reader-based kits, where the instrument, per-test cost and calibration upkeep limit use. GAIN's DFQT+ platform and connected dosifiers (Sanku) digitise records but depend on voluntarily entered or machine-side data. Strip developers are optimising binders for heat stability. The blind spot is that every existing or pending test treats the readout as private information belonging to the tester. Fortification fails mainly because the party who tests (mill, inspector, enumerator) gains from selective or fabricated reporting. A card whose calibration lives on a server needs no reader or lot-calibration upkeep, and it turns each subsidised test into a data point the payer can trust. That data stream justifies the subsidy that holds the user price near US$1.

## Core Concept
**Keyed spike vector.** Every zone or lane i carries a pre-dried analyte dose a_i = A0 + Δ·π(i). The offset A0 and the permutation π are derived from HMAC-SHA256(K_lot, serial) and dispensed per card by a non-contact digital dispenser or inkjet. The sample adds an unknown concentration c to all zones, so the signal is s_i = m·(c + a_i). The server regenerates a_i and solves for c by standard addition. The eye sees only c + a_i; with A0 unknown, a visual read stays uncertain by the width of the A0 range. A fabricated or replayed image must reproduce a secret ordering of six zones (1 in 720 by chance) and the correct spacing.

**Flour workflow (one tube, two sachets, about 20 minutes).**
1. Weigh 1.0 g flour (pocket scale or struck scoop) into 10 mL water with sachet A (17 mg NaHCO3, pH about 8). Shake 2 min. Folic acid dissolves as its salt.
2. Transfer 40 µL to a vial of 0.8 mL running buffer (PBS pH 7.4, 0.05% Tween-20, 0.1% ascorbate). This 21-fold dilution puts 1–5 mg/kg flour at roughly 5–24 ng/mL.
3. Add sachet B (72 mg NaHSO4) to the tube. Effervescence mixes it; the calculated pH is about 1.7 before flour buffering. This dissolves ZnO or ZnSO4 and releases phytate-bound zinc. Settle 3 min.
4. Apply about 80 µL of supernatant to the centre port of the zinc device.

**Zinc device.** A radial six-spoke wax-patterned chromatography paper feeds six 6-mm zones through a glass-fibre filter. Each zone holds:
- zincon, 8–10 nmol;
- borate or CHES buffer at pH 9.0, at least 2 µmol, against about 0.4 µmol acid carried in 10 µL;
- masking agents: ascorbate with fluoride or tartrate for iron, salicylaldoxime for copper (recipe to be validated; dithizone with thiosulfate at pH 4.7–5.5 is the alternative chromophore);
- the zinc spike.

With target T = 50 mg/kg (5 mg/L extract, 0.76 nmol per zone), A0 is drawn uniformly from 0.2–0.8 T and Δ = 0.5 T. The largest load, at c = 2T, is about 5.3 T (4 nmol), below the zincon loading. Read at 5 min against printed colour patches. Added zinc is total zinc minus the mill's unfortified-flour baseline, run once per grain lot.

**Folic acid device.** Three 2.5-mm nitrocellulose lanes share one sample pad. Each has a gold conjugate of bovine folate-binding protein (or an anti-folic-acid antibody or nanobody), a folic acid–BSA test line and a control line. The lane conjugate pads carry secret folic acid spikes A0, A0+8 and A0+16 ng/mL-equivalent, with A0 drawn from 2–8. The server solves s_j = k·f_lot(c + a_j) for the scale k and concentration c, using the lot's four-parameter logistic curve. Read at 10–15 min.

**Decode and authenticity.**
1. The app extracts zone intensities and sends serial, intensities, batch code and time. This fits in one SMS where data coverage is poor.
2. The server fits by weighted least squares, with a prior on the lot slope (about ±10%).
3. It accepts the card only if residual chi-square and slope fall within lot limits. Each card is thus also a blinded spike-recovery proficiency test of the operator.
4. It returns zinc and folic acid in mg/kg with intervals and a dosing correction, and writes the same values to the registry simultaneously.

By error propagation, single-card precision is about 15–25% (1σ) for 4–7% zone RSD, and about 10–15% for triplicate cards. These are estimates.

**Contract layer.** Chemistry reads the nutrient; the contract cannot. The contract solves the non-physics half.
- **Disclosure gate.** Cards are packed in the premix sack, for example four per 25-kg sack (one per 25 t at 250 g/t). Serials are bound to the premix lot certificate, so cards ride the existing supply chain and the cost sits inside the premix price. Unaccounted serials score as failures.
- **Self-report discount** (after Kaplow and Shavell). A self-disclosed out-of-band batch pays a fee f_s below p·F and gets same-day correction.
- **Two-sided blind verification.** With probability p, a buyer or inspector runs their own card on a draw from the same batch code. Neither side sees a result before commitment. If |x − y| exceeds 2.5·√(σx² + σy² + σs²), a sealed third split goes to a referee laboratory (AAS or HPLC). The party farther from the referee value pays the fee and forfeits bond F.
- **Truthful sampling condition.** F > g·Q/p. With premix saving g of about US$2/t (estimate), Q = 25 t and p = 0.1, F must exceed US$500. Laboratory cost is incurred only off-equilibrium.
- **Fault routing.** The measured ratio of folic acid to added zinc is compared with the certificate ratio. Both low at the correct ratio indicates mill under-dosing. Zinc on target with low folic acid indicates premix potency loss, charged to the supplier's bond.

**Surveillance card.** The same keyed lanes run on 20–40 µL of fingerstick blood.
- **Folate:** whole-blood lysate, diluted 1:11 in 1% ascorbate, incubated 30–90 min, run at pH 9.3 and normalised to haemoglobin colour. The WHO threshold of 906 nmol/L red-cell folate becomes about 33 nmol/L in lysate, within the strip window. Red-cell folate is less perturbed by acute illness than serum folate.
- **B12:** a silver-enhanced competitive lane, after NutriPhone.
- **Inflammation:** CRP and AGP lanes supply covariates. The server reports raw and regression-adjusted values.
- **Incentive:** enumerators are paid per authentic decoded card, which removes the gain from fabrication.

## Physics & Logical Feasibility
All reagents and formats are existing:
- zincon is a standard zinc chromophore at pH 9;
- protein-binding folate assays are routine;
- on-paper standard addition is published;
- per-card variable dispensing is ordinary digital printing.

The balances close. Sachet B leaves 0.4 mmol HSO4− and 0.2 mmol SO4²− in 10 mL, giving a calculated pH of about 1.7. Zone buffer exceeds delivered acid five-fold. Zincon exceeds maximum zinc two-fold. Analyte windows match the strip ranges after stated dilutions.

Three limits apply:
- Standard addition corrects multiplicative matrix effects only. Additive interference from fortificant iron depends on masking and baseline subtraction.
- Concealment is partial and statistical, bounded by the A0 range, and it costs about 20% precision against open standard addition. It is an economic gate, not cryptography.
- The card cannot prove which flour was tested. Sample truthfulness rests on the verification contract.

## Implementation Readiness & Key Constraints
Roadmap (24 months; estimated budget US$0.85M, under the US$1M ceiling):
- **Months 0–6:** lock zinc masking and folic acid strip chemistry on wheat and maize flour against ICP and HPLC.
- **Months 4–10:** keyed dispensing, HMAC key service, SMS decode.
- **Months 8–16:** accelerated stability at 40 °C and 75% RH in desiccated foil; validation in two mills.
- **Months 14–24:** contract pilot with one premix supplier, 10–20 mills and a referee laboratory; surveillance-card bench study.

Dependencies are binder supply (folate-binding protein or licensed nanobody), a regulator or neutral trustee to hold keys and bonds, and legal standing of card results as screening evidence. Estimated bill of materials is US$0.55–0.90 per card at 100,000 cards or more per year. A reusable kit (scale, tube, dropper) costs about US$10.

## Utility & Purpose
Millers get a number in about 20 minutes and can correct feeder drift the same day; over-dosing wastes premix, so they have a private reason to test. Regulators get unselected, authenticated batch data without owning instruments. Premix suppliers are protected from blame for mill under-dosing and exposed when potency is short. Buyers such as school-feeding programmes and bakeries can verify deliveries. Health teams get district maps of folate and B12 status with inflammation covariates from enumerators who cannot fabricate entries. Underdosed batches are caught before they reach shops, which is where the present system fails.

## Potential Applications & Impact
The card extends to maize flour, rice kernels (after grinding), salt and bouillon by changing extraction sachets, and to an iron zone using ferrozine. The keyed-spike principle is general. Any field assay where the tester has a stake in the outcome can use it: water quality self-monitoring, aflatoxin at grain intake, medicine quality screening, antenatal anaemia surveys.

Borrowing from urban data platforms, each batch becomes an entity with observations from independent sources, in an open schema. Operators share data as a condition of service, as cities require of mobility operators. Any card manufacturer can register key services, avoiding vendor lock-in. Over time, district fortification coverage and biomarker maps sit in one commons, so programmes can see where delivered dose and status diverge.

## Market/Adoption Feasibility (If Applicable)
At one card per 25 t, testing costs about US$0.04 per tonne against roughly US$2 per tonne for premix (estimate), so bundling raises sack price by about 1–2%. No reader purchase, calibration visits or cold chain are needed. Adoption levers are premix tenders that specify bundled cards, recognition schemes and procurement eligibility tied to registry standing, and donor subsidy justified by the data produced. Barriers are connectivity (mitigated by SMS decode), trust in key custody, and the need for an accredited referee laboratory within reach, although it is used rarely.

## Risk & Counterarguments
- **Chemistry.** Iron fortificants may defeat zinc masking in some formulations. Folate-binding-protein strips may lose activity in heat. The B12 lane must reach about 150 pmol/L, the hardest target and unproven on this format.
- **Precision.** Single-card precision is semi-quantitative.
- **Gaming.** Mills can buy open tests privately. Colluding mill–verifier pairs can swap samples before commitment; random assignment of verifiers and market draws reduce but do not remove this.
- **Security.** Key leakage breaks concealment for a lot.
- **Legal.** Bonds and penalties need statutory or contractual footing, and due process requires the referee step.
- **Ethical.** Blood results concealed from enumerators must still be returned to participants.

## Open Questions & Future Research Directions
- Which masking recipe holds across NaFeEDTA, ferrous fumarate and electrolytic iron?
- Does a subtractive variant, with secret sub-stoichiometric EDTA loads so zones bracket c, recover precision (estimated 6–10%) without iron artefacts?
- What A0 range best trades concealment against error?
- Can holotranscobalamin replace total B12 if a suitable antibody is accessible?
- How large is the inflammation correction for B12 and folate in practice, and is stratification safer than regression?
- What audit probability and bond size do pilots show to be sufficient?
- Can time-locked offline decoding serve sites without any signal?

## Novelty Threshold Justification
**Medium Novelty**: a cross-domain synthesis of published parts around one new mechanism. The closest prior art for concealment is [US11648562B2](https://patents.google.com/patent/US11648562/en), which hides a test line among positional decoys for anonymity. The closest for calibration is [paper-based standard addition](https://digitalcommons.calpoly.edu/cgi/viewcontent.cgi?article=1055&context=chem_fac) with open, known spikes. What is new is making the secret a per-card vector of analyte doses, so a single key yields calibration, concealment and an assay-authenticity test. Also new is binding that key to premix lots and a self-report and dual-verification contract with fault routing by the folic acid to zinc ratio. The search found no disclosure of secret-spike standard addition, but three searches are not exhaustive.

## References & Prior Art Checks
From recall (no URL checked):
- Kaplow & Shavell, "Optimal Law Enforcement with Self-Reporting of Behavior," J. Political Economy, 1994.
- Townsend, costly state verification, J. Economic Theory, 1979.
- Lee et al., NutriPhone B12, Scientific Reports, 2016.
- BioAnalyt iCheck; GAIN DFQT+; Mobility Data Specification.
- WHO flour fortification recommendations (2009); WHO red-cell folate guideline (2015).

**Prior art searched:**
1. "lateral flow test result obfuscated scrambled line positions unreadable by naked eye decoded by smartphone key encrypted readout"
   - [US11648562B2](https://patents.google.com/patent/US11648562/en)
   - [US9851366B2](https://patents.google.com/patent/US9851366B2/en)
2. "rapid on-site test folic acid fortified flour lateral flow folate binding protein zinc paper-based colorimetric fortification quality control"
   - [Zinc dithizone assay](https://link.springer.com/article/10.1007/s11694-026-04594-2)
   - [QuImpact folic acid rapid test](https://quimpact.org/project/folic-acid-rapid-test/)
   - [Aptamer Group/Imperial folate strip](https://www.technologynetworks.com/proteomics/product-news/rapid-folate-test-targets-food-fortification-programs-413475)
   - [Serum folate lateral flow](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6550397/)
   - [Nu3Px iron sensor](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6682910/)
3. "paper-based analytical device built-in standard addition pre-deposited analyte spikes randomized secret per-device key anti-fabrication proof of assay smartphone"
   - [Paper-based standard addition assays](https://digitalcommons.calpoly.edu/cgi/viewcontent.cgi?article=1055&context=chem_fac)
   - [Calibrant-loaded PADs](https://www.sciencedirect.com/science/article/abs/pii/S0925400517312145)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/keyed-standard-addition-test-cards-for-disclosure-gated-zinc-and-folate-assurance)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-keyed-standard-addition-test-cards-for-disclosure-gated-zinc-and-folate-assurance)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-keyed-standard-addition-test-cards-for-disclosure-gated-zinc-and-folate-assurance)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Keyed-Standard-Addition-Test-Cards-for-Disclosure-Gated-Zinc-and-Folate-Assurance.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Keyed-Standard-Addition-Test-Cards-for-Disclosure-Gated-Zinc-and-Folat.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Keyed-Standard-Addition-Test-Cards-for-Disclosure-Gated-Zinc-and-Fol.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/JJha-Glrv_TPfu9x6vGQVrTKl2QSdm2AohL9ra33Dso)
- [View Implementation Guide on Arweave](https://arweave.net/wzWnZfDBpgyTIXmRJDnLi1Rtiz_bkEjFU84JumjZx6I)

**Suggested Citation:**
> Unpatentable.org (2026). *Keyed Standard-Addition Test Cards for Disclosure-Gated Zinc and Folate Assurance.* Defensive Publication Series.
> https://unpatentable.org/innovation/keyed-standard-addition-test-cards-for-disclosure-gated-zinc-and-folate-assurance

---

```json
{
  "domain": "Life Sciences & Biotechnology",
  "subdomain": "Biosensors & Bioelectronics",
  "published": "2026-12-11",
  "arweave_main_tx": "JJha-Glrv_TPfu9x6vGQVrTKl2QSdm2AohL9ra33Dso",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "wzWnZfDBpgyTIXmRJDnLi1Rtiz_bkEjFU84JumjZx6I",
  "value_unlocked": "$30B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0

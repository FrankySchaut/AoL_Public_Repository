# Architecture of Limitation (AoL) — Public Repository

This repository provides a publicly accessible reference surface for the Architecture of Limitation (AoL), its philosophical expressions and selected records of their development and examination.

AoL is an ongoing philosophical enquiry concerned with limitation, proportion, relation and the conditions under which inferences can be formed, examined and carried. It makes no claim to philosophical novelty, completeness or authority over independent enquiry.

## Public K0 release

**[K0_r8.yaml](constraints/K0_r8.yaml)** is the current steward-approved public K0 release, accepted on **19 December 2026**. Its component identifier remains `K0_v43`, and `MD_v1_43` remains its retained manuscript designation. Revision r7 restored historical chapters and established the present chapter-and-movement addressing; r8 preserves that restored philosophical text unchanged while revising the public-use invocation and integrity arrangements.

K0 is an originating philosophical expression and a significant reference surface in the development of AoL, but **K0 is not exhaustive of AoL**. Canonical designation identifies an adopted artefact within a documented lineage; it does not establish the truth, adequacy or philosophical authority of its propositions.

K0 may be examined, criticised and used as a declared reference in philosophical research, comparative enquiry and AI-assisted reasoning. The presence or invocation of its text does not establish that a model has fully received or interpreted it, remained conditioned by it, or produced a concordant or valid result. K0 has no autonomous execution, governance, measurement or evidentiary authority.

## Lineage and stewardship

The **[K0 lineage and provenance report](constraints/AoLOS_v2_K0_Lineage_Report.md)** (document `AoLOS-v2-LR-K0-001`) is the consolidated record accepted by the steward on **19 December 2026**. It traces the earlier AoLOS v2 control identity, the restoration of Chapters 9, 11 and 41 in r7, and the r8 transition to an externally inspectable file identity and a limited invocation declaration. The report is a stewardship and historical reference, not a second canonical constraint or a certificate of philosophical adequacy.

This repository is maintained in relation to *SP-43.v2 — Ethical Stewardship and Lineage Declaration for the Architecture of Limitation*, adopted on 8 December 2026. SP-43.v2 establishes commitments concerning proportional limitation, public access, attribution, source-addressable examination and the preservation of historical records. It distinguishes authorship and provenance from exclusive ownership of philosophical ideas and recognises the independence of critical or derivative enquiry. Historical expressions remain attributable to their original conditions; their preservation does not imply continuing acceptance of every proposition.

## File identity and independent verification

A whole-file SHA-256 reference for the public K0 file is supplied in **[SHA256SUMS.txt](SHA256SUMS.txt)** at the repository root. The checksum applies to the complete published bytes of `constraints/K0_r8.yaml`, rather than only to the manuscript body embedded within the YAML. A user may independently calculate the digest of that file and compare it with the manifest, using a deterministic tool of their choice.

From the repository root, an environment providing the `sha256sum` utility can run:

```sh
sha256sum -c SHA256SUMS.txt
```

A successful comparison identifies correspondence with the manifest's declared file bytes. It does not independently establish the trustworthiness of the manifest, the philosophical validity of K0 or an LLM's semantic uptake. Git revision references should be retained when referring to a specific published state, since links to `main` may change. Where Git checkout settings change line endings, verify the published file bytes rather than assuming a locally converted working copy is byte-identical.

No model-side hashing, integrity verdict or checksum report is required for K0 invocation. The decision to verify the file and the responsibility for that external comparison rest with the steward or user. A declaration of invocation identifies a reference and review scope; it is not itself an integrity certificate.

## Licensing and reuse

The designated public K0 material is licensed under **[Creative Commons Attribution–NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/)**. Subject to the licence conditions, the copyrighted expression may be reproduced, redistributed, translated and adapted for non-commercial purposes, with appropriate attribution and identification of modifications.

Commercial uses of the copyrighted material outside that licence require a separately agreed permission from the rights holder, unless otherwise permitted by law. Copyright in the expression does not grant exclusive ownership of AoL's philosophical ideas or methods. Attribution does not imply authorial endorsement, and an adaptation does not thereby acquire canonical status or concordance with AoL.

See **[LICENSE.md](LICENSE.md)** for the repository's licence notice and the link to the official legal terms. Other materials, including historical or third-party records, are covered only where expressly identified as licensed.

## Authorship and independent enquiry

**Originating author and steward:** F. L. Schaut  
**ORCID:** [0009-0002-0713-3829](https://orcid.org/0009-0002-0713-3829)

Public examination, criticism, comparison and independent philosophical enquiry are welcome within the applicable legal permissions. Attribution and preserved provenance enable inspection of sources and changes; neither can establish the validity of an inference. This repository provides access to deliberately designated public artefacts and does not imply disclosure of private working records or authority over independent interpretations of AoL.

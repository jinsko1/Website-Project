---
title: "Intro to RAAS"
date: "2026-11-14"
type: posts
categories:
    - "hypertension"
---
This series covers blood pressure regulation, renal sodium handling, vascular resistance, sympathetic activity, and the multifarious causes of hypertension.

Ultimately, angiotensin II[^numerals] and aldosterone are the main renin–angiotensin–aldosterone system (RAAS) effectors. Angiotensin II is produced during the proteolytic cascade beginning with the cleavage of angiotensinogen by the protease renin[^renin], generating angiotensin I, which is a decapeptide (10 AA peptide). This cleavage step is also the rate-limiting step of the cascade. The next step involves the removal of 2 AA by angiotensin-converting enzyme (ACE) to produce the octapeptide angiotensin II. Angiotensin II subsequently triggers the secretion of aldosterone from the zona glomerulosa, the outermost layer of the adrenal cortex. Aldosterone has both genomic (binding to the intracellular mineralocorticoid receptor and subsequent translocation of the receptor–hormone complex to the nucleus) and nongenomic effects (including signaling pathways involving IP3 production and protein kinase C activation)[^raas].

Other derivatives of angiotensin I & II (e.g., angiotensin 2–10, angiotensin 2–8) are associated with their respective enzymes, receptors, and functions. They may be considered part of the broader RAS[^RAS].

Regulation of RAAS occurs partly via baroreceptors in the aortic arch and the carotid sinus --> SNS --> β1 receptors on JG cells --> renin secretion. Renin secretion is also regulated by renal perfusion pressure and NaCl delivery to the macula densa. Consequently, deletion of β1-adrenergic receptors in mice has been associated with decreased renin expression and secretion.

One of the major effects of angiotensin II involves decreased perfusion through the kidneys, while increasing systemic blood pressure and promoting fluid retention by the tubules. This can sometimes decrease urine output to less than a fifth of normal flow under certain experimental conditions.

Renal salt conservation occurs via changes in the GFR and stimulation of salt reabsorption along the nephron. There seems to be some debate as to whether angiotensin II has a more pronounced effect on the afferent or efferent arteriole, but this distinction has clinical significance because preferential efferent arteriolar constriction can help maintain GFR, whereas afferent arteriolar constriction tends to decrease it.

```mermaid
flowchart TD
    AGT["Angiotensinogen"]
    REN["Renin<br/>(kidney)"]
    AI["Angiotensin I<br/>Ang-(1–10)"]
    AII["Angiotensin II<br/>Ang-(1–8)"]
    A19["Ang-(1–9)"]
    A17["Ang-(1–7)"]
    A15["Ang-(1–5)"]
    AIII["Angiotensin III<br/>Ang-(2–8)"]
    AIV["Angiotensin IV<br/>Ang-(3–8)"]
    AA["Angiotensin A"]
    ALA["Alamandine"]

    AT1["AT1 receptor"]
    AT2["AT2 receptor"]
    AT4["AT4 receptor"]
    MAS["Mas receptor"]
    MRG["MrgD receptor"]

    REN -.->|"cleaves"| AGT
    AGT -->|"Renin"| AI

    AI -->|"ACE"| AII
    AI -->|"ACE2"| A19
    AI -->|"NEP"| A17

    A19 -->|"ACE / other peptidases"| A17
    AII -->|"ACE2"| A17
    AII -->|"APA"| AIII
    AIII -->|"APN"| AIV

    AII -->|"Decarboxylation<br/>(MLDAD)"| AA
    AA -->|"ACE2"| ALA

    A17 -->|"ACE"| A15
    A17 -->|"Decarboxylation"| ALA

    AII -.->|"binds"| AT1
    AII -.->|"binds"| AT2
    AIV -.->|"binds"| AT4
    A17 -.->|"binds"| MAS
    ALA -.->|"binds"| MRG

    classDef precursor fill:#e8edf3,stroke:#64748b,color:#1e293b
    classDef peptide fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef receptor fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef enzyme fill:#fef3c7,stroke:#d97706,color:#92400e

    class AGT,REN precursor
    class AI,AII,A19,A17,A15,AIII,AIV,AA,ALA peptide
    class AT1,AT2,AT4,MAS,MRG receptor
```

[^numerals]: There's no real reason aside from convention for using Roman numerals rather than Arabic numerals. The number also isn't indicative of biological activity or peptide length. The peptides were named historically as they were characterized. As one may imagine, this sometimes makes memorizing cascades rather difficult. That being said, the Roman numerals do help distinguish conventional peptide names from amino acid sequence notation, e.g., angiotensin II vs. Ang-(2–8), which is angiotensin III.

[^renin]: Produced in the juxtaglomerular cells as a zymogen, renin is formed through proteolytic activation of prorenin. The N-terminal prosegment is cleaved from prorenin, exposing the active site to form renin. Renin secretion increases in response to reduced renal perfusion pressure, decreased NaCl delivery to the macula densa, and sympathetic stimulation. As explained above, renin itself is not inherently vasoconstrictive. In fact, angiotensin I, the product of angiotensinogen cleavage by renin, is also only slightly vasoconstrictive. Only after angiotensin II production do the classical pressor effects of RAAS become prominent. Much of the conversion from I to II occurs in the endothelium of pulmonary vessels. ACE2 is a related but distinct enzyme of major pathological relevance, as it serves as the cellular entry receptor for SARS-CoV-2. The effects of the respiratory infection can be systemic, although this cannot be attributed solely to the widespread expression of ACE2. The physiology material comes out of Guyton and Hall.

[^raas]: Triebel, Hannah, and Hayo Castrop. 2024. “The Renin Angiotensin Aldosterone System.” Pflugers Archiv 476 (5): 705–13. https://doi.org/10.1007/s00424-024-02908-1.

[^RAS]: Textbooks and papers will distinguish the terms RAAS from RAS; these are not mutually exclusive. They're essentially referring to the same system, except RAAS explicitly includes aldosterone, which needn't be involved in every physiological response that increases blood pressure, i.e., sodium retention is not absolutely required to increase blood pressure; rather, one can rely solely on vasoconstriction. Angiotensin II can trigger both vasoconstriction and aldosterone secretion, but both do not necessarily occur to the same extent. The information comes out of the paper discussed.
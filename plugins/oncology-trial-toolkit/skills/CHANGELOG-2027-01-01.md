# Cancer Mutation Atlas — data refresh, 1 Jan 2027

Source: cBioPortal, TCGA PanCancer Atlas 2018 studies (mutated samples / sequenced samples).

## Changed (moved by 2 percentage points or more)
- Lung squamous cell carcinoma, KMT2D: 20% -> 23% (111/484)
- Testicular germ cell tumour, KIT: 18% -> 13% (20/149)

## Notes added (figure kept; TCGA cohort differs from the defined entity)
- Pancreatic adenocarcinoma, TP53: TCGA ~60% (107/179), low tumour purity; 72% kept (high-purity cohorts)
- Glioblastoma, TP53: TCGA ~31% (125/397), cohort predates WHO 2021 and includes IDH-mutant tumours; 28% kept
- High-grade serous ovarian, TP53: TCGA MC3 calls ~71% (~373/523); curated re-sequencing ~96% kept

## Newly checked, within 2 points (no change)
LUSC TP53 84%; BRCA TP53 ~32%, CDH1 12%; STAD TP53 49%, ARID1A 25%; LIHC TP53 30%;
LGG IDH1 ~77%; HNSC TP53 ~69%, FAT1 22%; BLCA TP53 49%; KIRC PBRM1 36%; UCEC PIK3CA ~51%;
PRAD TP53 12%; THCA NRAS 8%; SARC TP53 33%; ACC TP53 20%, CTNNB1 15%; PCPG HRAS 10%.
Re-checked: LUAD KRAS 30%, UVM GNAQ 50%.

"~" = estimated from a truncated API page (about +/-2 points).

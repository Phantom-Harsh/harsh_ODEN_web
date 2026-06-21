---
title: 'Conclusions, Main Findings, and Future Multi-Scale Goals'

---

## Conclusions, Main Findings, and Future Multi-Scale Goals


## Paper 1


Title:
Posterior-Aware Motor Phenotyping with Multimodal Imaging Validation in Parkinson's Disease


Overleaf - 
1. Sent to MICCAI - https://www.overleaf.com/project/69a0b047fe102f56dc9c2236

2. Expanded MICCAI - https://www.overleaf.com/project/6a15ae4d76dc21a0171ed82f
( but this same was upadated to Paper 4. So need to verify once the dfference! )


Citation-style entry:
Tirhekar, H. M., Yadav, P., & Bajaj, C. (2026). Posterior-aware motor phenotyping with multimodal imaging validation in Parkinson's disease. Manuscript prepared for MICCAI 2026.

**Double-blind citation-style entry:**
Anonymized Authors. (2026). Posterior-aware motor phenotyping with multimodal imaging validation in Parkinson's disease. Manuscript prepared for MICCAI 2026.


**Main conclusion:**
This paper concludes that probabilistic, posterior-aware Bayesian mixture modeling can identify a robust five-state motor phenotyping structure in Parkinson's disease and link those motor states to multimodal imaging evidence. The paper's core message is not only that motor phenotypes can be clustered, but that posterior uncertainty, hierarchy, imaging validation, and external transfer should be treated as central parts of the phenotyping model.

Main findings:

- A Bayesian Gaussian mixture model sweep across 2,912 configurations selected an effective five-state motor phenotype solution on 29,366 PPMI MDS-UPDRS-III assessments.
- The manuscript presents posterior triage as a way to distinguish decisive assignments from boundary or mixed cases.
- It reports hierarchical reconciliation between five-state and eight-state views using Cramer's V, positioning the model as multi-scale rather than forcing one cluster count to be the only truth.
- It validates motor-derived phenotypes against DaTSCAN SPECT and FreeSurfer structural MRI.
- It reports image-derived striatal asymmetry indices as clinically meaningful signals, especially for tremor-dominant versus axial-dominant profiles.
- It applies the PPMI-trained model to BioFIND without refitting, framing external transfer as a generalization check.

Future multi-scale goals for this paper:

- Add longitudinal atrophy trajectories to test whether imaging changes follow the motor phenotypes over time.
- Extend from ROI-level imaging to voxel-wise morphometry and richer image-level analysis.
- Strengthen patient-level longitudinal modeling so visit-level states are not mistaken for immutable patient subtypes.
- Treat five-state and eight-state models as nested resolutions of a phenotype hierarchy.
- Move from motor-plus-imaging validation toward a larger multi-scale framework that can eventually include molecular markers, genetics, therapy exposure, and progression outcomes.


## Paper 2

Title:
Motor Phenotyping for Trial Enrichment in Parkinson's Disease: Identifying Rapid Progressors Across Four Cohorts

Overleaf Link - https://www.overleaf.com/project/6962d10242c6b39744ae7644


Citation-style entry:
Tirhekar, H. M., Yadav, P., & Bajaj, C. (2026). Motor phenotyping for trial enrichment in Parkinson's disease: Identifying rapid progressors across four cohorts. Manuscript in preparation.

Main conclusion:
This paper concludes that multi-cohort motor phenotyping can identify reproducible phenotype structure and a clinically important rapid-progressor subgroup that may be useful for future trial enrichment. The translational message is restrained: the rapid-progressor construct and enrichment use case are promising but require prospective validation before clinical or regulatory use.

Main findings:

- The manuscript analyzes a large multi-cohort motor-phenotyping dataset and frames PD motor heterogeneity as a barrier to therapeutic trial success.
- It reports 70 motor phenotype clusters from HDBSCAN with high internal validity.
- It identifies a Rapid Progressor subgroup representing 16.6% of the analyzed longitudinal cohort, with accelerated motor decline of about +2.02 UPDRS points per visit.
- It reports that LRRK2 G2019S carriers have a higher motor burden, approximately +4.35 MDS-UPDRS Part III points.
- It connects phenotype discovery with trial enrichment, arguing that rapidly progressing patients may be better suited for disease-modification studies than unstratified cohorts.
- It includes digital biomarkers, CSF alpha-synuclein SAA, and LRRK2 status as supporting modalities, but the primary paper identity remains motor phenotyping for trial enrichment.

Future multi-scale goals for this paper:

- Prospectively validate the Rapid Progressor subgroup in independent cohorts.
- Link the 70 phenotypes to treatment response, including levodopa optimization, DBS outcomes, and kinase inhibitor response.
- Develop a regulatory pathway for phenotype-based enrichment biomarkers.
- Expand beyond motor-only phenotyping into cognition, sleep, autonomic symptoms, DAT/PET imaging, and genetics such as GBA1 and SNCA.
- Convert retrospective enrichment hypotheses into prospective clinical-trial design simulations and, eventually, trial-ready biomarker qualification.


---


## Paper 3


Title:
Integrated Genetic, Molecular, and Wearable Sensor Biomarkers Enable Bayesian Machine Learning-Driven Precision Stratification in Parkinson's Disease: A Comprehensive Multi-Cohort Validation Study

Citation-style entry:
Tirhekar, H. M., Yadav, P., & Bajaj, C. (2025). Integrated genetic, molecular, and wearable sensor biomarkers enable Bayesian machine learning-driven precision stratification in Parkinson's disease: A comprehensive multi-cohort validation study. medRxiv preprint.

Main conclusion:
This paper argues that Parkinson's disease precision stratification should be mechanism-based rather than symptom-only. It integrates four evidence layers: LRRK2 genetics, molecular biomarkers, wearable IMU digital motor biomarkers, and prodromal markers, then uses Bayesian machine learning to create probabilistic patient stratification with uncertainty and reproducibility controls.

Main findings:

- LRRK2 G2019S is associated with increased PD risk: prevalence ratio 1.92 and sex-adjusted OR 2.73.
- LRRK2 carriers show higher motor severity, reported as +4.35 MDS-UPDRS Part III points with 95% CI [1.95, 6.47].
- Wearable IMU sensors quantify clinically meaningful digital biomarkers: arm swing asymmetry prevalence 27% and dual-task gait cost 14.87%.
- Molecular markers are positioned as mechanism-linked tools: phospho-LRRK2 for kinase activity/therapeutic monitoring and CSF alpha-synuclein seed amplification for synucleinopathy/differential-diagnosis support.
- Prodromal markers identify early-risk biology: olfactory dysfunction 50.2% and RBD 37.5%.
- Bayesian clustering via Evidence Lower Bound selection reports Silhouette=0.535 with bootstrap Jaccard stability 0.769.
- A probabilistic risk prediction model reports AUC=0.717 and calibration slope=1.197.
- The paper emphasizes code-result traceability and TRIPOD+AI-style reporting as part of its biomedical ML contribution.

Future multi-scale goals for this paper:

- Convert the current cross-sectional biomarker framework into longitudinal progression modeling using PPMI and LRRK2 follow-up data.
- Add time-to-event analyses for motor complications, cognitive decline, conversion, and treatment-response milestones.
- Integrate DaT-SPECT and structural MRI to anatomically validate dopaminergic and cholinergic pathway dysfunction.
- Use available RNA specimens for transcriptomic pathway validation, especially LRRK2/Rab/autophagy-lysosomal biology.
- Add other PD genetic axes, including GBA1, SNCA, PINK1, PRKN, VPS35, and polygenic risk scores.
- Develop reliability-weighted multi-scale evidence fusion: genetics, molecular assays, prodromal symptoms, digital gait behavior, clinical motor scores, imaging, and treatment exposure should each contribute as a separate evidence layer rather than being collapsed into one unstructured feature table.
- Prospectively validate the model before clinical decision support, trial enrollment, or regulatory biomarker qualification.

Bullets:

- This paper is our mechanism-based precision stratification paper.
- Its central contribution is the integration of genetic, molecular, wearable, prodromal, and Bayesian ML evidence into one reproducible PD stratification framework.
- It connects LRRK2 genetic status to both PD risk and motor burden, making it directly relevant for kinase-inhibitor trial stratification.
- It adds wearable gait biomarkers as scalable, remote, real-world digital endpoints.
- It treats phospho-LRRK2 and CSF alpha-synuclein seed amplification as molecular layers for therapeutic monitoring and biological diagnosis.
- Its future multi-scale goal is to evolve into a longitudinal, reliability-weighted precision-medicine model that links biology, imaging, digital behavior, clinical progression, and treatment response.

-----

## Paper 4


**Refit-stability-calibrated multimodal motor-state trajectories reveal Parkinsonian heterogeneity in PPMI**

Tirhekar, H. M., Yadav, P., and Bajaj, C. 

Overleaf : https://www.overleaf.com/project/6a1ee654b88779f184853322

**Main Conclusion**
Our current paper concludes that Parkinsonian motor heterogeneity should not be treated as fixed hard subtype labels. Instead, the better unit is a **posterior/refit-stability-calibrated motor-state trajectory**: stable enough to summarize a patient’s dominant motor family, dynamic enough to capture transitions, severity-aware enough to avoid merely discretizing MDS-UPDRS burden, and soft enough to be linked to imaging and external endpoint gradients.

**Main Findings**
- We developed **PC-MSM**, a posterior/refit-stability-calibrated multimodal motor-state framework for PPMI/BioFIND.
- In 29,366 aligned PPMI motor-posterior visits across 4,773 participant identifiers, patient-level state families were stable on average, with modal-family fraction 0.925.
- Motor states were not static: 25.5% of patients transitioned state over follow-up.
- Severity explains major motor-domain variance, but residual motor-profile structure remains after multiple severity-deconfounding checks.
- BGMM posteriors were mathematically confident but empirically overconfident under patient-blocked refits: posterior confidence 0.989 versus bootstrap consistency 0.849.
- Posterior uncertainty was clinically meaningful: entropy/gap and posterior vectors predicted future state transition.
- Patient-held-out models predicted future axial burden and transition better than simple autoregressive or baseline models.
- DaTSCAN plus FreeSurfer ROI features recovered patient-level soft motor posterior distributions with moderate but calibrated performance.
- Imaging-only unsupervised mixtures did not reproduce the same taxonomy, suggesting imaging is related to motor states but not interchangeable with motor-derived phenotypes.
- BioFIND transfer reproduced clinical endpoint gradients, supporting external face validity rather than definitive transportability.
- The paper’s final claim is intentionally restrained: these are **calibrated, dynamic, imaging-associated motor-state profiles**, not “five true biological PD subtypes.”

**Future Multi-Scale Paper Goals**
- Build a **multi-agentic, multiscale clinical AI support system** for PD precision diagnosis and treatment planning.
- Treat the current motor-state posterior trajectory as one clinically interpretable layer in a broader generative system.
- Integrate multiple biological and clinical scales:
  - genetic/mutation/risk information,
  - transcriptomic/proteomic pathway stress,
  - alpha-synuclein or aggregation markers when available,
  - dopaminergic terminal loss,
  - structural and functional imaging,
  - digital gait/wearable motor behavior,
  - medication and therapy exposure,
  - clinical progression and treatment outcomes.
- Use **stage-aware, reliability-weighted evidence integration**, not naive concatenation of all modalities.
- Extend the current framework toward therapy-response modeling, including LEDD and a possible therapy-exposure inefficiency index.
- Use DBS-related motor-state trajectories only as a future decision-support layer, not as an autonomous DBS target-selection tool.
- Prospectively validate whether posterior motor-state trajectories can support cohort stratification, trial enrichment, and treatment-response hypothesis generation.

**One-Sentence Summary**
The current paper establishes a calibrated motor-state trajectory framework; the future paper should generalize it into a multiscale, reliability-weighted generative AI system that links motor behavior, imaging, biomarkers, genetics, therapy exposure, and outcomes for PD precision medicine.

----
# Research Report: Liver-Kidney-Data
*Generated: 2026-12-07 UTC*

## Executive Summary

This report identifies and analyzes several key publicly available datasets for liver and kidney imaging research. The datasets vary in size, annotation quality, and the types of clinical data they contain. Notable collections include the Liver Tumor Segmentation Benchmark (LiTS) and the Kidney Tumor Segmentation (KiTS19) dataset, which offer extensive CT scans with detailed annotations for segmentation tasks. For liver cancer research, the Primary Liver Cancer CECT Imaging Dataset (PLC-CECT) provides multi-phase CT scans and diverse cancer subtypes. In the kidney domain, the RCC-AID dataset offers voxel-level segmentation for renal cell carcinoma from TCGA cohorts. Emerging datasets and ongoing initiatives like those from UK Biobank highlight a trend towards larger, multi-modal datasets with richer clinical data.

## Key Announcements and Dataset Highlights

### Liver Datasets

*   **The Liver Tumor Segmentation Benchmark (LiTS)**: This established dataset contains 131 CT volumes for training and 70 for testing, featuring primary and secondary liver tumors with varied characteristics. It has been widely used for liver and liver tumor segmentation research.
*   **Primary Liver Cancer CECT Imaging Dataset (PLC-CECT)**: A comprehensive collection of 3D contrast-enhanced CT (CECT) scans from 275 liver cancer patients (HCC, ICC, cHCC-CCA) and 83 non-cancer subjects. It includes multi-phase CT scans (Plain, Arterial, Venous, Delayed) and annotations for liver and lesion regions.
*   **LiverHccSeg**: This dataset provides multiphasic MRI scans with liver and HCC tumor segmentations from two radiologists, along with inter-rater agreement analysis. It includes 17 cases for liver segmentation and 14 for tumor segmentation.
*   **OpenSwissHCC**: A multiphasic DCE-MRI dataset of 132 scans from patients with chronic liver disease, including HCC-positive (63) and HCC-negative (69) cases. It offers segmentations for up to 5 lesions per patient.
*   **Duke Liver Dataset (MRI)**: This dataset comprises 2146 abdominal MRI series from 105 patients, with manual segmentations for liver and series labels. It's suitable for training segmentation and classification models.
*   **TCGA-LIHC (The Cancer Genome Atlas Liver Hepatocellular Carcinoma Collection)**: A collection of clinical images matched with genomic and pathological data from The Cancer Genome Atlas, focusing on hepatocellular carcinoma.

### Kidney Datasets

*   **KiTS19 Challenge Data**: This dataset includes CT imaging, segmentation masks, and clinical outcomes for 300 kidney tumor patients. The training set consists of 210 CT scans with annotations for kidney and kidney tumors.
*   **RCC-AID (Renal Cell Carcinoma AI Dataset)**: Provides voxel-level segmentation annotations for CT imaging from three TCGA renal cell carcinoma (RCC) cohorts (clear cell, papillary, chromophobe). It includes 129 annotated CT scans from 91 patients.
*   **UK Biobank Imaging Data**: A large-scale resource with extensive imaging data (including abdominal MRI) from over 500,000 participants, offering rich clinical and lifestyle information. Recent studies leverage this for kidney volume and function analysis.
*   **Hyper and Multispectral Kidney Image dataset**: A collection of 20,000 hyperspectral and multispectral kidney images for classifying normal versus tumor tissue.
*   **Open Kidney Dataset**: Offers over 500 annotated B-mode ultrasound images of kidneys with polygon annotations for four classes, aimed at promoting AI research in ultrasound.
*   **CT-ORG**: While not exclusively kidney-focused, this dataset includes CT scans with labeled kidneys among other organs, useful for multi-class organ segmentation.

### Lung Datasets (for context on annotation quality and scale)

*   **LIDC-IDRI (Lung Image Database Consortium)**: A large, well-annotated dataset of thoracic CT scans (1018 cases) with marked pulmonary nodules, created through a rigorous multi-radiologist annotation process.

## Notable Papers

*   **The Liver Tumor Segmentation Benchmark (LiTS)**: This paper details the setup and results of the LiTS challenge, highlighting the performance of various segmentation algorithms on a diverse dataset of liver CT scans.
*   **The KiTS19 Challenge Data**: Describes the KiTS19 challenge dataset, comprising CT imaging, segmentation masks, and clinical outcomes for 300 kidney tumor patients, intended to advance kidney tumor segmentation research.
*   **RCC-AID: Renal Cell Carcinoma AI Dataset for Medical Imaging Research**: Introduces the RCC-AID dataset with voxel-level segmentation annotations for CT imaging of renal cell carcinoma, aiming to support reproducible AI research.
*   **Primary Liver Cancer CECT Imaging Dataset**: Presents a new, large dataset of CECT scans for various primary liver cancer subtypes, addressing the limitations of existing datasets in comprehensive phasing and subtype coverage.
*   **Associations of MRI-derived kidney volume, kidney function, body composition and physical performance in ≈38 000 UK Biobank participants**: This study utilizes UK Biobank MRI data to explore associations between kidney volume and other health parameters, showcasing the potential of large biobanks for organ research.

## What to Watch

*   **UK Biobank Expansion**: Continued growth and accessibility of the UK Biobank data, particularly imaging data, will likely yield new opportunities for large-scale studies on liver and kidney diseases.
*   **Emerging Multi-modal Datasets**: Datasets combining imaging with genomic, clinical, and other multi-omics data are becoming more prevalent, offering a richer basis for research. Examples include TCGA-LIHC and MMIST ccRCC.
*   **Advancements in Annotation Standards**: As seen with LIDC-IDRI and LiverHccSeg, there is a continuous effort to improve annotation quality and provide inter-rater agreement metrics, which are crucial for robust model development.
*   **New Challenge Datasets**: Future challenges and benchmark competitions are expected to release new datasets or augment existing ones, pushing the state-of-the-art in segmentation and detection.

## Possible Clinical Relevance

The datasets identified are crucial for developing and validating AI algorithms that can aid in the early detection, diagnosis, segmentation, and treatment planning for liver and kidney diseases, including various types of cancer. Accurate segmentation of tumors and organs from medical images can lead to more precise measurements of tumor burden, improved surgical guidance, and better monitoring of treatment response. Datasets with extensive clinical data can also help in identifying predictive biomarkers and understanding disease progression, ultimately contributing to more personalized patient care. For instance, advancements in liver tumor segmentation can directly impact the management of hepatocellular carcinoma (HCC) and other hepatic malignancies, while improved kidney segmentation and analysis can aid in the diagnosis and management of renal cell carcinoma (RCC) and chronic kidney disease (CKD).

## Sources

*   The Liver Tumor Segmentation Benchmark (LiTS).
*   [1904.00445] The KiTS19 Challenge Data: 300 Kidney Tumor Cases with Clinical Context, CT Semantic Segmentations, and Surgical Outcomes - arXiv
*   Challenge Data - KiTS19
*   Hyper and Multispectral Kidney Image dataset - Kaggle
*   Primary Liver Cancer CECT Imaging Dataset
*   The Cancer Imaging Archive: LIDC-IDRI - Kaggle
*   The Lung Image Database Consortium (LIDC) and Image Database Resource Initiative (IDRI): A Completed Reference Database of Lung Nodules on CT Scans | NIST
*   Deep Learning-Based Liver Tumor Segmentation from Computed Tomography Scans with a Gradient-Enhanced Network - MDPI
*   Lung Nodule Segmentation (LIDC-IDRI) — Preparing Data for Inference | by Hannah Do
*   Associations of MRI-derived kidney volume, kidney function, body composition and physical performance in ≈38 000 UK Biobank participants: a population-based observational study - Oxford Academic
*   The Lung Image Database Consortium (LIDC) and Image Database Resource Initiative (IDRI): A Completed Reference Database of Lung Nodules on CT Scans - PMC - NIH
*   ljwa2323/PLC_CECT - GitHub
*   RCC-AID: Renal Cell Carcinoma AI Dataset for Medical Imaging Research - Zenodo
*   The state of the art in kidney and kidney tumor segmentation in contrast-enhanced CT imaging: Results of the KiTS19 challenge - PMC
*   3-fold Cross-Validation for Kidney Tumor Segmentation on the KiTS19 dataset via MIScnn
*   Enhanced Pulmonary Nodule Detection and Classification Using Artificial Intelligence on LIDC-IDRI Data - Xia & He Publishing Inc.
*   LiverHccSeg: A publicly available multiphasic MRI dataset with liver and HCC tumor segmentations and inter-rater agreement analysis - PMC
*   C4KC-KITS - The Cancer Imaging Archive (TCIA)
*   Liver and Liver Tumor Segmentation - Kaggle
*   RCC-AID: Renal Cell Carcinoma AI Dataset for Medical Imaging Research | medRxiv
*   Subset of LiTS Dataset for Liver and Tumor Segmentation | Zenodo
*   [1901.04056] The Liver Tumor Segmentation Benchmark (LiTS) - arXiv
*   A Large-Scale Cohort Study of Kidney Diseases Based on the UK Biobank Database
*   OpenSwissHCC: a multiparametric liver MRI dataset with multiple tumor and liver segmentations of pre-treatment hepatocellular carcinomas | Zenodo
*   Blood–Liver–Kidney Tri-Organ Imaging Dataset - Mendeley Data
*   TCGA-LIHC - The Cancer Imaging Archive (TCIA)
*   Automated analysis of the UK Biobank MRI data for the assessment of multi-organ involvement in disease | Semantic Scholar
*   MMIST ccRCC Dataset
*   CT-ORG - The Cancer Imaging Archive (TCIA)
*   Publicly available medical imaging datasets for research and analysis. - GitHub
*   cradleai/LKS-Dataset: This is the official repo for the Liver Kidney Stomach dataset introduced in the paper: SOS: Selective Objective Switch for Rapid Immunofluorescence Whole Slide Image Classification. · GitHub
*   Genetic screens of imaging-derived kidney volumes identify genes linked to kidney function
*   Top Liver Datasets and Models - Roboflow Universe
*   Open Kidney Dataset | kidneyUS
*   Imaging data - UK Biobank
*   Duke Liver Dataset: A Publicly Available Liver MRI Dataset with Liver Segmentation Masks and Series Labels - PMC
*   TCGA-KIRC | The Cancer Genome Atlas Kidney Renal Clear Cell Carcinoma Collection
*   Figure 2 - Liver, colon, kidney data - Dataset - DCOR
*   kidney Semantic Segmentation Model by liver segmentation - Roboflow Universe
*   Duke Liver Dataset (MRI) - Zenodo
*   Awesome-Medical-Dataset/resources/HCC-TACE-Seg.md at main - GitHub
*   Cancer Imaging Archive - NCI
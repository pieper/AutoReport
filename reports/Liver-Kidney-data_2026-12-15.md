# Research Report: Liver-Kidney-Data
*Generated: 2026-12-15 UTC*

## Executive Summary

This report synthesizes information on freely available liver and kidney datasets, focusing on those suitable for research into diseases like cancer. Key findings highlight the growing availability of annotated imaging data, particularly from The Cancer Imaging Archive (TCIA) and through collaborations within The Cancer Genome Atlas (TCGA). Several new and updated datasets have emerged, offering larger patient cohorts, higher quality scans, and more comprehensive clinical data. The trend towards open-access and non-restrictive licenses (e.g., CC BY) is also notable, fostering reproducibility and broader research participation.

## Key Announcements and Dataset Highlights

### The Cancer Imaging Archive (TCIA) & The Cancer Genome Atlas (TCGA)

TCIA remains a primary repository for medical imaging data, often linked with genomic and clinical information from TCGA. Several collections are particularly relevant:

*   **TCGA-LIHC (Liver Hepatocellular Carcinoma):** Provides CT imaging data linked to clinical, genetic, and pathological information. While images are heterogeneous due to multi-institutional collection, matched patient identifiers allow for exploration of genotype-phenotype correlations.
*   **TCGA-KIRC (Kidney Renal Clear Cell Carcinoma):** Offers CT imaging data for kidney cancer patients, also linked with clinical, genetic, and pathological data. Similar to LIHC, image heterogeneity is present due to varied acquisition protocols across institutions.
*   **TCGA-KICH (Kidney Chromophobe):** Similar to KIRC, this collection provides radiological images for kidney chromophobe cases, with supporting clinical and genomic data available.
*   **TCGA-KIRP (Kidney Renal Papillary Cell Carcinoma):** This collection also contributes to the TCGA initiative, providing imaging data for kidney cancer research.
*   **Colorectal-Liver-Metastases (CRLM):** This dataset includes preoperative CT scans and segmentation objects for patients with colorectal liver metastases, along with clinical, pathological, and survival data. It focuses on quantitative image analysis and includes segmentations of the liver, tumors, and vessels.
*   **HCC-TACE-SEG:** This dataset comprises pre- and post-treatment CT data from 105 patients with hepatocellular carcinoma (HCC), including semi-automatic segmentations of the liver, tumors, and vessels. It is valuable for predicting tumor response to TACE and training segmentation algorithms.
*   **C4KC-KiTS (Kidney and Kidney Tumor Segmentation Challenge):** This collection contains CT scans and manual semantic segmentations of kidneys and tumors from the KiTS19 challenge. It includes data from 210 patients treated for kidney tumors.

### New and Updated Datasets

*   **RCC-AID (Renal Cell Carcinoma AI Dataset):** This dataset provides voxel-level segmentation annotations for CT imaging from TCGA renal cell carcinoma cohorts (KIRC, KIRP, KICH). It aims to support reproducible AI research by offering readily usable annotations for segmentation, detection, and classification tasks. It includes 129 annotated CT scans from 91 patients.
*   **LiMT (Multi-task Liver Image Benchmark Dataset):** This new dataset is designed for multi-task learning, supporting liver and tumor segmentation, multi-label lesion classification, and lesion detection from arterial phase-enhanced CT. It contains CT volumes from 150 cases with annotations calibrated by clinicians.
*   **Primary Liver Cancer CECT Imaging Dataset:** This dataset includes contrast-enhanced CT scans from 275 liver cancer cases (HCC, ICC, cHCC-CCA) and 83 non-cancer subjects. It features annotations of liver and lesion regions and aims to improve diagnostic classification and segmentation models. Access is restricted and requires a request.
*   **MMIST ccRCC Dataset:** This dataset is curated from CPTAC-CCRCC and TCGA-KIRC, providing multi-modal data (CT, MRI, WSI, Genomics, Clinical) for clear cell renal cell carcinoma (ccRCC). It aims to assist in estimating prognosis for this common type of kidney cancer.
*   **Open Kidney Ultrasound Dataset:** This dataset offers over 500 2D B-mode abdominal ultrasound images with two sets of expert annotations for kidney segmentation. It aims to address the lack of open ultrasound data for kidney research.

### Kaggle and Other Repositories

*   **Kaggle:** A variety of liver and kidney datasets are available on Kaggle, ranging from clinical data for disease prediction to imaging datasets for segmentation.
    *   **Kidney Disease Dataset:** A collection of clinical and laboratory data for chronic kidney disease (CKD) analysis and prediction.
    *   **Liver Cancer Multiclass Dataset:** Contains 11,002 MRI images for multi-class liver cancer classification, with CC0 license.
    *   **Liver Diseases & Liver Patient Dataset:** These datasets contain clinical and lifestyle information for liver disease prediction.
    *   **CT KIDNEY DATASET: Normal-Cyst-Tumor and Stone:** A dataset for kidney disease analysis using CT scans.
    *   Numerous other liver-specific datasets for segmentation and classification are available.
*   **Mendeley Data:** The Chronic Kidney Disease (CKD) dataset, derived from Kaggle, offers 158 valid samples for CKD analysis.
*   **Zenodo:** Hosts various datasets, including the **HCC-TACE-SEG** dataset and CT scans from **TCGA-LIHC** for cirrhosis classification.

## Notable Papers

*   **RCC-AID: Renal Cell Carcinoma AI Dataset for Medical Imaging Research:** This work introduces a new, annotated CT dataset for renal cell carcinoma, built upon TCGA data, to foster reproducible AI research.
*   **LiMT: a multi-task liver image benchmark dataset:** This paper presents a novel, public multi-task dataset for liver and tumor segmentation, classification, and detection, aiming to advance computer-aided diagnosis.
*   **Primary Liver Cancer CECT Imaging Dataset:** This study describes a large dataset of contrast-enhanced CT scans for various primary liver cancer subtypes, intended for diagnostic and segmentation model development.
*   **The Duke Liver Dataset:** This dataset offers a large collection of abdominal MRI series with liver segmentation masks, suitable for training series classification and liver segmentation models.
*   **Open Kidney Ultrasound Dataset:** This paper introduces the first publicly available kidney ultrasound dataset with expert annotations for segmentation, addressing a gap in ultrasound data availability.
*   **LiverHccSeg: A publicly available multiphasic MRI dataset with liver and HCC tumor segmentations:** This work provides a curated MRI dataset for liver and HCC tumor segmentation, including inter-rater agreement analysis.

## What to Watch

*   **Ongoing TCGA Data Curation:** TCIA and TCGA continue to expand their collections. Monitoring their updates for new liver and kidney cancer imaging datasets is crucial.
*   **Development of Multi-task Datasets:** Datasets like LiMT, which support multiple tasks (segmentation, detection, classification) within a single collection, are emerging and will likely become more prevalent.
*   **Advancements in Segmentation Quality:** Datasets with high-quality, multi-rater annotations, such as those from challenges like KiTS19 and the new RCC-AID, will be key for benchmarking advanced segmentation algorithms.
*   **Expansion of Multi-modal Data:** Datasets like MMIST ccRCC, incorporating CT, MRI, WSI, genomics, and clinical data, represent a significant trend towards more holistic research.

## Possible Clinical Relevance

The availability of these datasets is critical for the development and validation of AI-powered tools that can:

*   **Improve Cancer Detection and Diagnosis:** More accurate and earlier detection of liver and kidney cancers through advanced image analysis.
*   **Enhance Treatment Planning and Response Prediction:** Datasets with detailed annotations and clinical outcomes (e.g., HCC-TACE-SEG, Colorectal-Liver-Metastases) can help predict treatment efficacy and personalize therapy.
*   **Facilitate Disease Monitoring:** Longitudinal data and segmentation masks can aid in tracking disease progression or response to treatment.
*   **Aid in Early Detection of Chronic Diseases:** Datasets like the Kidney Disease Dataset and related Kaggle collections can support the development of models for predicting and managing chronic kidney disease.
*   **Reduce Radiologist Workload:** Automated segmentation and detection tools can assist radiologists by highlighting areas of interest and performing tedious segmentation tasks, allowing them to focus on complex interpretation.

## Sources

*   Kidney Disease Dataset - Kaggle
*   RCC-AID: Renal Cell Carcinoma AI Dataset for Medical Imaging Research | medRxiv
*   TCGA-LIHC - The Cancer Imaging Archive (TCIA)
*   RCC-AID: Renal Cell Carcinoma AI Dataset for Medical Imaging Research - Zenodo
*   C4KC-KiTS - The Cancer Imaging Archive (TCIA)
*   Primary Liver Cancer CECT Imaging Dataset
*   Kidney Function Health Dataset - Kaggle
*   RCC-AID: Renal Cell Carcinoma AI Dataset for Medical Imaging Research - Zenodo
*   Find Open Datasets and Machine Learning Projects | Kaggle
*   Liver Cancer Multiclass Dataset - Kaggle
*   RCC-AID: Renal Cell Carcinoma AI Dataset for Medical Imaging Research
*   LiverHccSeg: A publicly available multiphasic MRI dataset with liver and HCC tumor segmentations and inter-rater agreement analysis - PMC
*   LiMT: a multi-task liver image benchmark dataset - arXiv
*   B-MODE-AND-CEUS-LIVER - The Cancer Imaging Archive (TCIA)
*   Data from the training set of the 2019 Kidney and Kidney Tumor Segmentation Challenge (C4KC-KiTS) - Cancer Imaging Archive Wiki
*   Liver and Liver Tumor Segmentation - Kaggle
*   Non-alcohol fatty liver disease (NAFLD) - Kaggle
*   Liver Histopathology (Fibrosis) Ultrasound Images - Kaggle
*   Chronic Kidney Disease Dataset - Mendeley Data
*   Liver Diseases - Kaggle
*   CT KIDNEY DATASET: Normal-Cyst-Tumor and Stone - Kaggle
*   MMIST ccRCC Dataset
*   TCGA Kidney Cancers - UCI Machine Learning Repository
*   Collection Details TCGA-KICH | IDC - Imaging Data Commons
*   TCGA-KIRC (Kidney Renal Clear Cell Carcinoma) Collection
*   TCGA-KIRC (Kidney Renal Clear Cell Carcinoma) - Hugging Face
*   COLORECTAL-LIVER-METASTASES - The Cancer Imaging Archive (TCIA)
*   The Liver Kidney Stomach Dataset - COVE - Computer Vision Exchange
*   Awesome-Medical-Dataset/resources/HCC-TACE-Seg.md at main - GitHub
*   TCGA-LIHC (Liver Hepatocellular Carcinoma) - Hugging Face
*   TCIA/TGCA-LIHC portal venous phase CT-scans for cirrhosis classification | Zenodo
*   chronic kidney disease - Kaggle
*   HCC-TACE-SEG - The Cancer Imaging Archive (TCIA)
*   Duke Liver Dataset: A Publicly Available Liver MRI Dataset with Liver Segmentation Masks and Series Labels - PMC
*   Open Kidney Dataset | kidneyUS
*   The state of the art in kidney and kidney tumor segmentation in contrast-enhanced CT imaging: Results of the KiTS19 challenge | Request PDF - ResearchGate
*   A Tumour and Liver Automatic Segmentation (ATLAS) Dataset on Contrast-Enhanced Magnetic Resonance Imaging for Hepatocellular Carcinoma - MDPI
*   cradleai/LKS-Dataset: This is the official repo for the Liver Kidney Stomach dataset introduced in the paper: SOS: Selective Objective Switch for Rapid Immunofluorescence Whole Slide Image Classification. · GitHub
*   Blood–Liver–Kidney Tri-Organ Imaging Dataset - Kaggle
*   C4KC-KiTS: Refinement of the submitted DICOM SEGs · Issue #2 · ImagingDataComplex/TCIA-IDC-Coordination - GitHub
*   The Open Kidney Ultrasound Data Set - arXiv
*   Liver Data with metadata - Kaggle
*   Liver Patient Dataset | Kaggle
*   A Comprehensive CT Dataset for Liver Computer Assisted Diagnosis - BMVA Archive
# Research Report: Liver-Kidney-Data
*Generated: 2026-11-30 UTC*

### Executive Summary

This report outlines freely available datasets for liver and kidney research, focusing on those with a high number of patient scans, good scan quality, comprehensive annotations, and additional clinical data. Emphasis has been placed on datasets featuring well-described diseases like cancers, and those with non-restrictive licenses (CC BY preferred). Recent advancements include the release of more detailed annotated datasets for Hepatocellular Carcinoma (HCC) and Renal Cell Carcinoma (RCC), with improved multi-phasic CT and MRI scan availability. These datasets are crucial for developing and validating AI models in medical imaging, with significant potential for clinical application in diagnosis, segmentation, and treatment planning.

## Key Announcements

### Liver Datasets

*   **ATLAS Dataset (A Tumour and Liver Automatic Segmentation):** This dataset provides 90 liver-focused contrast-enhanced MRI scans of patients with unresectable Hepatocellular Carcinoma (HCC), along with corresponding segmentation masks for the liver and tumors. It's highlighted as the first public dataset of its kind for HCC.
*   **Primary Liver Cancer CECT Imaging Dataset:** A large dataset from a single institution containing 278 cases of liver cancer (HCC, Intrahepatic Cholangiocarcinoma, Combined Hepatocellular-Cholangiocarcinoma) and 83 non-liver cancer subjects. It includes full-phase 3D CECT images (Plain, Arterial, Venous, Delayed) with annotated liver and lesion regions.
*   **OpenSwissHCC:** A curated dataset of 132 multiparametric DCE-MRI scans from patients with chronic liver disease, including both HCC-positive (63) and HCC-negative (69) patients. It features detailed lesion metadata, LI-RADS scores, and segmentation across multiple sequences.
*   **LiMT (Multi-Task Liver Image Benchmark Dataset):** This dataset comprises 150 CT volumes of liver images with annotations for liver and tumor segmentation, multi-label lesion classification, and lesion detection. It includes normal cases and four types of liver diseases.
*   **Duke Liver Dataset (DLDS):** Contains 2146 abdominal MRI series (113,280 images) from 105 patients with a clinical indication of liver cirrhosis. It includes manually segmented liver masks for 310 image series and can be used for series classification and liver segmentation models.
*   **Annotated Ultrasound Liver Images Dataset:** A collection of annotated ultrasound images of the liver, with annotations for liver outlines and liver mass regions, classified into benign, malignant, and normal cases.

### Kidney Datasets

*   **RCC-AID (Renal Cell Carcinoma AI Dataset):** This dataset provides voxel-level segmentation annotations for CT imaging from TCGA RCC cohorts (clear cell, papillary, chromophobe). It includes 129 annotated CT scans from 91 patients and is openly available for segmentation, detection, and classification tasks.
*   **C4KC-KITS (Kidney and Kidney Tumor Segmentation Challenge 2019):** This collection contains CT scans and segmentations from 210 patients with manual semantic segmentations of kidneys and tumors. The segmentations correspond to the arterial phase.
*   **UCSF Renal Mass CT Dataset:** This dataset provides 831 3D multiphase CT exams of renal masses, registered across phases with annotations identifying the masses.
*   **Open Kidney Ultrasound Data Set:** The first publicly available dataset of kidney B-mode ultrasound images with multi-class semantic segmentation annotations. It includes 514 anonymized images from over 500 patients with expert annotations.
*   **CT KIDNEY DATASET: Normal-Cyst-Tumor and Stone:** Contains 12,446 unique CT images from patients diagnosed with kidney tumors, cysts, normal findings, or stones. Images are from both contrast and non-contrast studies.

### Multi-Organ Datasets

*   **Blood–Liver–Kidney Tri-Organ Imaging Dataset:** A multi-modal dataset including blood cell detection, liver tissue analysis (classification), and kidney tissue analysis (classification).
*   **CHAOS (Combined (CT-MR) Healthy Abdominal Organ Segmentation):** Provides abdominal CT and MR scans from healthy subjects with annotations for the liver, kidneys, and spleen.

## Notable Papers

*   **ATLAS:** Introduces the ATLAS dataset, the first public dataset providing contrast-enhanced MRI of HCC with annotations for liver and tumor segmentation.
*   **Primary Liver Cancer CECT Imaging Dataset:** Describes a large dataset of liver cancer CECT scans with comprehensive phasing and annotations, facilitating diagnostic and segmentation model development.
*   **RCC-AID:** Presents an open, annotated CT dataset for renal cell carcinoma research, aiming to foster reproducible AI research by providing voxel-level annotations.
*   **OpenSwissHCC:** Introduces a multiparametric liver MRI dataset with detailed annotations for HCC detection, segmentation, and characterization.
*   **LiMT:** Constructs a multi-task liver dataset for segmentation, classification, and detection, addressing the limitations of task-specific datasets.
*   **The Open Kidney Ultrasound Data Set:** Describes the first publicly available kidney ultrasound dataset with multi-class semantic segmentation annotations.
*   **C4KC-KITS:** Details the Kidney and Kidney Tumor Segmentation Challenge dataset, providing CT scans and manual segmentations for kidneys and tumors.
*   **KidneyNeXt:** Proposes a lightweight CNN architecture for multi-class renal tumor classification in CT imaging, evaluated on multiple datasets including the Kaggle CT KIDNEY dataset.

## What to Watch

*   **Continued growth in multi-modal and multi-phase imaging datasets:** Datasets like the Primary Liver Cancer CECT Imaging Dataset and OpenSwissHCC highlight the trend towards including multiple CT/MRI phases and modalities, which is crucial for detailed analysis and AI model robustness.
*   **Focus on diverse cancer subtypes:** Datasets like RCC-AID and Primary Liver Cancer CECT Imaging Dataset are increasingly providing data for specific subtypes of cancer (e.g., clear cell, papillary, chromophobe RCC; HCC, ICC), enabling more targeted AI development.
*   **Emphasis on open-source annotations and code:** Datasets such as RCC-AID are explicitly releasing their annotations and associated code to promote reproducibility and accessibility in AI research.
*   **Expansion of ultrasound data:** The Open Kidney Ultrasound Data Set and Annotated Ultrasound Liver Images Dataset show a growing effort to include ultrasound data, which is a widely used and cost-effective imaging modality.

## Possible Clinical Relevance

The availability of these comprehensive and well-annotated datasets is critical for advancing medical AI.

*   **Improved Diagnosis and Early Detection:** Datasets with detailed annotations for various cancer subtypes and conditions (e.g., RCC-AID, Primary Liver Cancer CECT Imaging Dataset, CT KIDNEY DATASET) can train AI models to detect and classify diseases with higher accuracy and at earlier stages, leading to better patient outcomes.
*   **Enhanced Segmentation for Treatment Planning:** Datasets like ATLAS, OpenSwissHCC, and C4KC-KITS provide precise segmentation masks for organs and tumors. This is vital for precise surgical planning, radiation therapy, and accurate dosimetry calculations.
*   **Personalized Medicine and Radiomics:** Datasets with rich clinical and radiological metadata (e.g., OpenSwissHCC, TCGA-LIHC) enable the development of radiomics models that can predict treatment response or patient prognosis, paving the way for more personalized treatment strategies.
*   **Reduced Reporting Time and Workload:** AI tools trained on these datasets, like BMVision for kidney cancer detection, can assist radiologists by automating parts of the analysis and report generation, potentially reducing diagnostic time and improving inter-reader agreement.
*   **Facilitating Research and Reproducibility:** The trend towards open-access datasets with clear licensing (e.g., CC BY 4.0) and shared code promotes collaborative research and allows for independent validation of AI models, accelerating clinical translation.

## Sources

*   A Tumour and Liver Automatic Segmentation (ATLAS) Dataset on Contrast-Enhanced Magnetic Resonance Imaging for Hepatocellular Carcinoma - Archive ouverte HAL: 
*   Primary Liver Cancer CECT Imaging Dataset: https://github.com/ljwa2323/PLC_CECT
*   The Liver Kidney Stomach Dataset - COVE - Computer Vision Exchange: https://cove.thecvf.com/datasets/the-liver-kidney-stomach-dataset
*   RCC-AID: Renal Cell Carcinoma AI Dataset for Medical Imaging Research | medRxiv: 
*   Blood–Liver–Kidney Tri-Organ Imaging Dataset - Mendeley Data: https://data.mendeley.com/datasets/pjs2h8xtym/1
*   LiverHccSeg: A Publicly Available Multiphasic MRI Dataset with Liver and HCC Tumor Segmentations and Inter-Rater Agreement Analysis - NIAID Data Ecosystem: https://data.niaid.nih.gov/
*   RCC-AID: Renal Cell Carcinoma AI Dataset for Medical Imaging Research - Melba Journal: 
*   LiMT: a multi-task liver image benchmark dataset - arXiv: https://arxiv.org/abs/2411.13727
*   The Open Kidney Ultrasound Data Set - arXiv: https://arxiv.org/abs/2403.05314
*   OpenSwissHCC: a multiparametric liver MRI dataset with multiple tumor and liver segmentations of pre-treatment hepatocellular carcinomas | Zenodo: https://zenodo.org/records/10714875
*   cradleai/LKS-Dataset: This is the official repo for the Liver Kidney Stomach dataset introduced in the paper: SOS: Selective Objective Switch for Rapid Immunofluorescence Whole Slide Image Classification. · GitHub: https://github.com/cradleai/LKS-Dataset
*   RCC-AID: Renal Cell Carcinoma AI Dataset for Medical Imaging Research - Zenodo: https://zenodo.org/records/10779073
*   C4KC-KITS - The Cancer Imaging Archive (TCIA): https://www.cancerimagingarchive.net/collections/c4kc-kits/
*   TCGA-LIHC - The Cancer Imaging Archive (TCIA): https://www.cancerimagingarchive.net/collections/tcga-lihc/
*   Dataset Details - Pidar: 
*   UCSF Renal Mass CT Dataset - Registry of Open Data on AWS: https://registry.opendata.aws/ucsf-rmac/
*   Open Kidney Dataset | kidneyUS: 
*   Annotated Ultrasound Liver images Dataset - Kaggle: 
*   Duke Liver Dataset: A Publicly Available Liver MRI Dataset with Liver Segmentation Masks and Series Labels - PMC: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11122766/
*   Liver - Datasets - PLCO - The Cancer Data Access System: https://cdas.cancer.gov/plco/datasets/
*   A preclinical CT and MRI Liver Imaging Dataset with Anatomical, Functional and Segmentation Data - PMC: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11016338/
*   Duke Liver Dataset (MRI) v2 - Zenodo: https://zenodo.org/records/8020426
*   CT KIDNEY DATASET: Normal-Cyst-Tumor and Stone - Kaggle: 
*   Datasets - UCI Machine Learning Repository: https://archive.ics.uci.edu/datasets
*   21 Best Free Healthcare Datasets for ML in 2026 - Unidata.pro: 
*   A clinically validated AI framework for kidney cancer detection and characterization - PMC: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10990651/
*   Artificial Intelligence in Renal Imaging: A Multi-Dataset Study for Kidney Disease Classification - MDPI: 
*   MadhumitaSushil/clinical_datasets: List of publicly-available clinical datasets - GitHub: https://github.com/MadhumitaSushil/clinical_datasets
*   A preclinical CT and MRI Liver Imaging Dataset with Anatomical, Functional and Segmentation Data. | Read by QxMD: 
*   Liver Kidney Stomach Immunofluorescence Dataset - UQ eSpace: https://espace.library.uq.edu.au/view/UQ:a6bf65d
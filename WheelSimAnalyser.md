
# Introduction

**WheelSimAnalyser** is a MATLAB-based data analysis pipeline developed to extract key features from the **WheelSimPhysio-2023** dataset. This tool simplifies the process of data preprocessing, feature extraction, and visualization, allowing researchers to efficiently analyze multimodal data collected from wheelchair simulator experiments.

This page provides instructions on how to use the software and outlines its key functionalities.

# Abstract

**WheelSimAnalyser** offers a streamlined solution for analyzing the complex data contained in the **WheelSimPhysio-2023** dataset. By automating data processing tasks, it enables users to focus on the interpretation of the physiological, questionnaire, and system performance metrics. This tool supports research in assistive technology, particularly in understanding power wheelchair mobility and user experiences in virtual training environments.

The tool's key features include:
- **Data Preprocessing**: Cleaning and standardizing physiological signals.
- **Feature Extraction**: Extracting relevant metrics from physiological, system, and questionnaire data.
- **Data Visualization**: Creating plots to visually represent key findings.

This tool accelerates the research process by offering a standardized pipeline that researchers can adapt for their own needs.

# Usage Instructions 

1. **Download the WheelSimPhysio-2023 Dataset**  
   The dataset can be found at [DOI link](https://doi.org/10.1016/j.dib.2024.110535) or at the [Mendeley Dataset Repository](https://data.mendeley.com/datasets/z6dfjh596r/2).

2. **Download or Clone the WheelSimAnalyser Code**  
   You can find the code in this repository by cloning it with the following command:  
   ```bash
   git clone https://github.com/deborasal/wheelsimanalyser.git
   ```
 OR 

You can find the full project files if in this repository by cloning it with the following command:  
   ```bash
   git clone https://github.com/deborasal/WheelSimPhysio-2023.git
   ```

3. **Run the Main Code**  
   To start the analysis, run the main script:  
   ```matlab
   wheelSimAnalyser.m
   ```

4. **Demo Video**  
   A demo video on how to use the tool will be provided here: [toDO - Add video link].

# Folder Tree Structure

The **WheelSimAnalyser** tool is organized in a folder structure to facilitate easy access and navigation. Below is a description of the folder structure:

```plaintext
WheelSimPhysio-2023/  -->Git repository root folder 
├── README.md
├── code/
│   └── WheelSimAnalyser/ --> Software root folder
│       ├── extractEDAFeatures.m
│       ├── extractSCRmetrics.m
│       ├── extractingIBIFeatures.m
│       ├── filteringTable.m
│       ├── readingBVP.m
│       ├── readingEDA.m
│       ├── readingHR.m
│       ├── readingIBI.m
│       ├── readingTags.m
│       ├── violin
│       │   ├── license.txt
│       │   └── violin.m 
│       └── wheelSimAnalyser.m. --> Main analysis code
└── dataset/ 
    ├── experiment-1-monitor/
    ├── experiment-2-vr/
    │   ├── vr-high-jerk/
    │   └── vr-low-jerk/
    └── processed-tables/ 
        ├── Descriptive_Plots_insight-type.png
        ├── Emotional_Metrics_comprehensive_plots.png
        ├── Other_Metrics_comprehensive_plots.png
        ├── Performance_Metrics_comprehensive_plots.png
        ├── allData.xlsx
        ├── allData.mat
        ├── allPhysiologicalFeatures.mat
        ├── allPhysiologicalFeatures_Baseline.mat
        ├── allPhysiologicalFeatures_Test.mat
        ├── allQuestionnaire_data.mat
        ├── allSystemData.mat
        ├── descriptiveStats.xlsx
        ├── experiment-type_subject-id_PhysiologicalFeatures.mat
        ├── experiment-type_subject-id_questionnaire_data.mat
        ├── experiment-type_subject-id_system_data.mat
```

- **data/raw**: Contains the original physiological, questionnaire, and simulator data from the WheelSimPhysio-2023 dataset.
- **data/processed**: Holds the post-processed data files (e.g., physiological features, simulator performance).
- **scripts**: Includes MATLAB scripts for each step: preprocessing, feature extraction, visualization, and the main WheelSimAnalyser file.

# Output Files

The **WheelSimAnalyser** tool generates several output files after running the analysis. Below is a brief description of the output files and their formats:

- **physiological_features.csv**: Contains extracted physiological features (e.g., HRV metrics, EDA metrics).
- **simulator_performance.csv**: Includes metrics related to the wheelchair simulator performance (e.g., completion time, collision count).

### Example of Output Data Visualization:
*Insert images here representing sample visualizations such as time series plots, bar charts of performance metrics, or statistical summaries.*

---



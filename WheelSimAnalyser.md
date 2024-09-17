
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
    └── processed-tables/ ---> Output Files after running the wheelSimAnalyser code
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

# Folder Tree and File Descriptions

Below is an overview of the main components of the **WheelSimAnalyser** data pipeline, as well as the input and output files used in the analysis:


### Folder/File Descriptions

- **Git Repository Root Folder**
    - **WheelSimPhysio-2023/**: Contains all the files and subdirectories associated with the dataset and code.
    - **README.md**: Provides metadata, analysis details, and usage instructions.

- **Software Root Folder**
    - **code/**: Contains the core MATLAB functions used in the analysis pipeline.
    
    Key scripts include:
    - **extractEDAFeatures.m**: Extracts features from Electrodermal Activity (EDA) data.
    - **extractSCRmetrics.m**: Computes Skin Conductance Response (SCR) metrics.
    - **extractingIBIFeatures.m**: Extracts features from Inter-beat Interval (IBI) data.
    - **filteringTable.m**: Preprocessing and cleaning function for the dataset.
    - **readingBVP.m, readingEDA.m, readingHR.m, readingIBI.m, readingTags.m**: Functions to read specific physiological and system data from the dataset.
    - **wheelSimAnalyser.m**: The primary script that runs the overall analysis workflow.

- **Input Files**
    - **dataset/**: Contains the WheelSimPhysio-2023 participant data and experimental data. It includes folders for each experimental condition:
        - **experiment-1-monitor/**: Data from the standard display condition.
        - **experiment-2-vr/**: Data from the VR condition, subdivided into:
            - **vr-high-jerk/**: Data for high-jerk VR experiments.
            - **vr-low-jerk/**: Data for low-jerk VR experiments.
        - **Files starting with `participant_*`**: These files contain participant-specific data such as physiological signals and system data.

- **Output Files**
    - **processed-tables/**: Contains processed analysis results and summary files, including:
        - **allData.xlsx**: A combined dataset in Excel format.
        - **allData.mat**: Combined data in MATLAB format.
        - **allPhysiologicalFeatures.mat**: All extracted physiological features.
        - **allPhysiologicalFeatures_Baseline.mat**: Baseline physiological features.
        - **allPhysiologicalFeatures_Test.mat**: Physiological features during test conditions.
        - **allQuestionnaire_data.mat**: Post-experiment questionnaire data.
        - **allSystemData.mat**: System performance data from the simulator.
        - **descriptiveStats.xlsx**: Descriptive statistics summary in Excel format.
        - **Files starting with `descriptive_plots_*.png`**: Descriptive image plots for each experiment group.
        - **Emotional_Metrics_comprehensive_plots.png**: Comprehensive plots for emotional metrics.
        - **Other_Metrics_comprehensive_plots.png**: Comprehensive plots for other metrics (e.g., arousal, dominance).
        - **Performance_Metrics_comprehensive_plots.png**: Comprehensive plots for performance metrics (e.g., collisions, completion time).
        - **Files named `experiment-type_subject-id_*`**: Files containing physiological, questionnaire, and system data segmented by experiment type and participant ID.

- **Visualization Tool**
    - **violin/**: Folder containing third-party code for generating violin plots, which are used to visualize feature distributions.
    - **violin.m**: The MATLAB function for generating violin plots.
    - **license.txt**: License information for the violin plot package.

---
### Example of Output Data Visualisation:
*Insert images here representing sample visualizations such as time series plots, bar charts of performance metrics, or statistical summaries.*




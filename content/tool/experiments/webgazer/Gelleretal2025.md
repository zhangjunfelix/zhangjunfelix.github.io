---
title: "Webcam VWP eye-tracking-Geller et al. (2025)"
date: 2026-04-19T15:37:41+08:00
draft: true
---

## Resources
### Anchor text resource

- [Language without borders: A step-by-step guide to analyzing webcam eye-tracking data for L2 research](https://doi.org/10.1016/j.rmal.2025.100226)

### Supplementary resources linked in the article

- [GitHub repository for manuscript, code, and data](https://github.com/jgeller112/L2_VWP_Webcam)
- [OSF repository for experimental materials (seems empty)](https://osf.io/be4jd/)
- [OSF repository for stimuli](https://osf.io/mgkd2/)
- [Gorilla open materials / task preview](https://app.gorilla.sc/openmaterials/953693)
- [webgazeR package repository](https://github.com/jgeller112/webgazer)

---

## Example study overview

This article uses a **webcam-based visual world paradigm (VWP)** experiment to show how online eye-tracking can be used in second language research. The study serves two purposes at once. First, it tests whether **lexical competition** during spoken word recognition can be observed with webcam eye-tracking. Second, it provides a worked example for the article’s step-by-step preprocessing tutorial using the **webgazeR** package. 

The experiment is a **conceptual replication of Sarrett et al. (2022)**. It focuses on **adult L2 Spanish speakers whose first language is English** and asks whether hearing a Spanish target word activates competitors both **within Spanish** and **across Spanish and English**. In other words, the study examines both **within-language competition** and **cross-linguistic competition** during online spoken word recognition. 

### Main research question

The central question is whether webcam-based eye-tracking can capture the same kind of competition effects that have been observed in lab-based VWP studies. The authors are especially interested in whether online methods can detect:

- **Spanish–Spanish competition** within the target language
- **Spanish–English competition** across the two languages
- differences between these competition conditions and a **no-competitor control** condition 

### Experimental design

The study includes **three conditions**:

1. **Spanish–Spanish (within-language) condition**  
   A Spanish competitor appears alongside the Spanish target. For example, a target such as *cielo* may activate the Spanish competitor *ciencia*.

2. **Spanish–English (cross-linguistic) condition**  
   A Spanish target is paired with an English phonological competitor. For example, *botas* may activate the English competitor *border*.

3. **No Competitor condition**  
   The display does not include a phonological competitor for the spoken Spanish target. 

### Task and procedure

Participants completed the study online. They were recruited through **Prolific** and then redirected to the **Gorilla** platform, which ran the experiment using **WebGazer.js**. On each trial, participants saw **four pictures** on the screen, heard a **spoken Spanish word**, and clicked the picture matching the target while their eye movements were recorded. 

The study also included several quality-control steps:

- a **headphone screener**
- **instructional setup videos**
- a **9-point calibration procedure**
- repeated recalibration during the experiment 

### Participants

Participants had to meet the following inclusion criteria:

- be **18–36 years old**
- be **native speakers of English**
- be **fluent in Spanish**
- live in the **United States** 
  
A total of **187** participants consented, **121** passed the headphone screener, **111** entered the VWP task, and the final analytic sample included **28 participants** after exclusions related to calibration, task accuracy, missing data, and sampling rate. 

### Materials and trial structure

The materials were adapted from **Sarrett et al. (2022)**. The full experiment contained **240 trials**:

- **120** Spanish–Spanish trials
- **60** Spanish–English trials
- **60** no-competitor trials 

Each trial followed a simple sequence:

1. a fixation cross
2. a preview screen with four images
3. a start button
4. presentation of the audio target
5. participant response while gaze data were recorded 
   s



---

## What is WebGazer.js?

**WebGazer.js** is a browser-based eye-tracking library written in JavaScript. Its goal is to estimate where a user is looking on the screen by using an ordinary webcam, without requiring specialized infrared eye-tracking equipment. A key idea behind WebGazer is that eye tracking should be possible in natural, everyday web use rather than only in tightly controlled laboratory settings.

Unlike traditional eye trackers, WebGazer.js is designed to run directly in the browser and to work with webcams already built into laptops and other devices. This makes it much more scalable and accessible for online research. At the same time, it is intended for **approximate gaze estimation**, not for the level of spatial precision typically achieved by high-end lab-based trackers.

### A core idea: self-calibration through user interaction

One of the most important ideas in WebGazer is **self-calibration**. Traditional eye trackers usually require an explicit calibration stage in which participants look at predefined points on the screen. WebGazer instead tries to learn continuously from what users naturally do on a webpage.

The system assumes that when users interact with a page, especially when they **click**, their gaze is directed at or very near the location of that interaction. These interaction points provide training examples. Over time, WebGazer builds a mapping between what the eyes look like in the webcam image and where the user is likely looking on the screen.

This means that WebGazer does not rely only on a one-time calibration routine. Instead, it keeps learning during use, which helps it adapt to natural movement and to changes in the user’s position.

### How WebGazer.js captures gaze positions

WebGazer estimates gaze position through several connected steps.

#### 1. It accesses the webcam and detects the face and eyes

First, WebGazer uses the webcam feed available through the browser. It works together with eye and face detection libraries to identify the user’s face and then locate the eye regions within that image. In the original WebGazer paper, the system was designed to work with multiple eye-detection libraries rather than depending on only one.

The eye detector does not yet tell the system where the user is looking. It only provides the visual input from which gaze will later be estimated.

#### 2. It extracts information from the eyes

Once the eye regions have been detected, WebGazer can represent them in two main ways.

The first approach is **pupil-based**. The system tries to identify the pupil location inside the eye region. This approach assumes that the iris is darker than the surrounding area, that it is roughly circular, and that the pupil lies near its center. Although these assumptions are not always perfectly true, they are often good enough for real-time estimation.

The second approach is **appearance-based**. Instead of reducing the eye to a single pupil point, WebGazer can treat the eye image itself as a set of visual features. In the paper, each eye is represented as a small image patch, which is then processed into a feature vector used for gaze prediction. This allows the model to use richer information from the eye’s appearance than pupil location alone.

#### 3. It maps eye information to screen coordinates

After extracting eye information, WebGazer must learn how these eye features correspond to points on the screen. This is the core prediction step.

The output of gaze estimation is typically an **x-coordinate** and a **y-coordinate** that indicate the predicted position of gaze on the display. To produce these coordinates, WebGazer fits regression models that learn from previous user interactions. In the original paper, the authors describe both a simpler linear mapping and a ridge-regression approach that uses richer eye-feature vectors.

So, in simple terms:

- the webcam captures the user’s eyes
- the system turns the eye image into features
- the model uses previous interaction-based examples to predict the current screen position
- the output is a gaze estimate in screen coordinates

#### 4. It learns from clicks and cursor movements

A particularly important feature of WebGazer is that it does not learn only from static calibration targets. It learns from **user behavior**.

The strongest training signal comes from **clicks**, because the system assumes that users usually look at what they click. In addition, the paper explores how **cursor movements** can also improve prediction. Since gaze and cursor often correlate during active pointing behavior, cursor motion can provide extra information for updating the model.

The paper also explores a **fixation buffer** idea: eye information from a short time window before a click may also be useful, because a click is often preceded by a brief fixation. This makes WebGazer not just a gaze detector, but a system that incorporates assumptions about how people visually coordinate with their cursor during web interaction.

#### 5. It updates continuously during use

Because WebGazer keeps receiving new interaction data, it can continue updating its mapping during browsing. This continuous updating is important because webcam-based eye tracking is sensitive to movement, posture changes, and local conditions. A model trained only once at the beginning might become inaccurate if the user shifts position, but a self-calibrating model can keep adapting.

### Why this approach matters

The major contribution of WebGazer is not just that it uses a webcam. Its real innovation is that it combines **browser-based eye tracking**, **real-time prediction**, and **self-calibration through ordinary user interactions**. That combination makes it possible to use gaze estimation in online environments that are far more natural and scalable than traditional lab setups.

This is why later work on webcam eye-tracking, including research tutorials that use WebGazer.js in platforms such as Gorilla, treats it as a key enabling technology for online eye-tracking studies.

### A simple summary

A simple way to think about WebGazer.js is this:

- it watches the user’s eyes through the webcam
- it detects visual features from the eye region
- it uses clicks and other interactions as clues to where the user was looking
- it learns a mapping from eye appearance to screen position
- it outputs approximate gaze coordinates in real time

### An important limitation

WebGazer is powerful because it is accessible and scalable, but it is still much less precise than research-grade eye trackers. The original paper emphasizes that it is most useful in contexts where an **approximate gaze location** is sufficient. Later methodological work also notes that webcam-based eye tracking is affected by lighting, head position, device quality, and sampling-rate variability, which is why careful preprocessing is necessary in research applications.


---



## Eye-tracking in the lab vs. online

Lab-based eye-tracking and online eye-tracking both aim to measure where people look, but they differ in equipment, precision, and research context.

### Lab-based eye-tracking

Lab-based eye-trackers usually use specialized hardware, often with infrared technology. They are designed for high precision under controlled conditions. In a lab, researchers can control lighting, screen setup, viewing distance, and head position more carefully. This usually leads to better spatial and temporal accuracy.

Because of this control, lab-based studies often produce cleaner data and stronger effects. Lab systems are especially useful when a study depends on very fine-grained timing or very precise gaze location.

### Online eye-tracking

Online eye-tracking usually relies on participants’ own devices. In webcam-based research, participants use a browser, an internet connection, and a built-in or external camera. This makes online eye-tracking much more accessible and scalable than lab-based testing.

A major advantage is that researchers can recruit participants more easily and from more diverse populations. Online methods also reduce the need for travel, lab visits, and specialized equipment.

### Where WebGazer.js fits in

WebGazer.js is a tool for **automated webcam eye-tracking**. It runs in the browser and estimates gaze position from webcam input. Because it works with ordinary webcams, it makes online eye-tracking possible without dedicated eye-tracking hardware.

A key feature of WebGazer.js is that it supports **real-time gaze estimation** and can improve predictions through calibration and user interaction. This makes it especially useful for online experiments that need approximate gaze information.

### Main differences between lab-based tracking and WebGazer.js

#### 1. Equipment

Lab-based eye-tracking uses specialized hardware.  
WebGazer.js uses an ordinary webcam in a web browser.

#### 2. Precision

Lab-based eye-trackers are much more precise in both space and time.  
WebGazer.js provides approximate gaze estimates and is less precise.

#### 3. Sampling rate

Lab-based systems can sample at very high rates.  
WebGazer.js usually works at much lower frame rates, often around webcam speed.

#### 4. Experimental control

Lab studies are conducted in controlled environments.  
Online studies depend on participants’ own settings, such as lighting, camera quality, screen brightness, head movement, and internet conditions.

#### 5. Accessibility

Lab-based studies require access to equipment and physical testing spaces.  
WebGazer.js makes eye-tracking more accessible because participants can take part remotely.

### Strength of online methods

Even though online webcam eye-tracking is less precise, studies show that WebGazer.js can still replicate many lab-based findings. This is especially promising for tasks such as the visual world paradigm, where broader gaze patterns may still be informative.

### Main limitation of WebGazer.js

The main limitation is data quality. Compared with lab-based eye-trackers, WebGazer.js is more affected by:
- lower sampling rates
- lower spatial precision
- temporal delays
- lighting and background conditions
- head position and movement
- variation across participants’ devices

As a result, online effects are often smaller and more variable than lab-based effects.

### Overall takeaway

Lab-based eye-tracking is best when a study needs high precision and strong experimental control. WebGazer.js is best when a study values accessibility, scalability, and remote participation, and when approximate gaze location is sufficient.



---





## Two types of data from Gorilla

According to Geller et al. (2025), Gorilla provides **two main types of data** for a webcam eye-tracking study: **behavioral, trial-level data** and **eye-tracking data**. Both are needed for analysis because they serve different purposes.

### 1. Behavioral, trial-level data

The behavioral data are stored in `.csv` files and contain the main trial information for the experiment. In the study, two behavioral files were used because the experiment had two versions.

These files include metadata for each trial, such as:

- which pictures appeared on the screen
- which object was the target
- reaction times
- audio presentation times
- which object the participant clicked

In simple terms, the behavioral data describe **what happened in each trial** and **how the participant responded**.

### 2. Eye-tracking data

The eye-tracking data are stored separately in the `raw` subfolder. Gorilla saves these data **one file per trial**, so the eye-tracking output is spread across many individual files.

These raw files include information such as:

- participant ID
- time since trial onset
- X and Y gaze coordinates
- convergence
- face confidence
- AOI screen-coordinate information

In simple terms, the eye-tracking data describe **where the participant looked over time** and include technical information about gaze estimation quality.

### Why both types are needed

These two data types complement each other:

- **behavioral data** tell you the structure and events of each trial
- **eye-tracking data** tell you the time course of gaze during each trial

To analyze webcam eye-tracking data properly, the two types of data must later be linked together. This allows the researcher to connect gaze samples with the correct trial, condition, timing information, and participant response.

### A key difference in file structure

The two data types are stored differently:

- behavioral data are stored in a small number of `.csv` files
- eye-tracking data are stored as many separate raw files, usually one per trial

Because of this, the eye-tracking files must usually be merged into a single dataset before analysis.







---



## Stages in webcam data analysis

Webcam data analysis: a sequence of preprocessing stages that turn raw gaze data into data that can be analyzed and visualized.

### 1. Reading in data

The first stage is to import the raw files. This usually includes both:

- **behavioral or trial-level data**, such as trial information, responses, and timing
- **eye-tracking data**, such as gaze coordinates collected across trials

Both kinds of data are needed because gaze samples must later be connected to the events of each trial.

### 2. Data exclusion

The next stage is to remove poor-quality data. This includes excluding participants or trials based on criteria such as:

- failed calibration
- low behavioral accuracy
- low sampling rate
- excessive missing or out-of-bounds gaze data

This step is especially important in webcam eye-tracking because online data are more variable than lab data.

### 3. Combining trial-level and eye-tracking data

After cleaning, the behavioral data and the gaze data are merged. This creates a dataset in which each gaze sample can be linked to the correct participant, trial, condition, and timing information.

This stage is important because eye-tracking data alone do not contain all the experimental information needed for analysis.

### 4. Assigning Areas of Interest (AOIs)

The next step is to determine where each gaze point falls on the screen. In visual-world studies, this usually means assigning gaze samples to **areas of interest**, such as the target image, competitor image, or distractor image.

This stage turns raw x-y coordinates into more interpretable categories.

### 5. Time binning

Because webcam data are noisy and unevenly sampled, the data are then organized into time bins.

This stage may involve:

- **downsampling**, to place gaze data into regular time windows
- **upsampling** (optional), when a researcher wants a denser time series for later processing

Time binning helps create a more stable time course for analysis.

### 6. Aggregating

After time binning, the data may be aggregated. This step is optional, but it is often useful when researchers want to summarize gaze patterns across trials, participants, conditions, or time windows.

Aggregation helps move from raw sample-level data to patterns that can be analyzed statistically.

### 7. Visualization

The final stage is visualization. Once the data have been cleaned, merged, assigned to AOIs, and organized over time, they can be plotted to show gaze patterns clearly.

Visualization is useful both for checking data quality and for presenting the main results.


---



### Why preprocessing is necessary

Because Gorilla saves data in many separate trial files, the first task is to **combine them into one dataset** for analysis. In addition, the raw folder may contain not only actual trial data but also **calibration files**, so calibration files need to be removed before analysis begins.

Another important point is that not every row in the raw files represents usable gaze data. Some rows contain metadata or other event information. For eye-tracking analysis, the relevant rows are the ones that contain actual gaze predictions.

### Key quality-related variables

Two variables are especially useful for understanding data quality:

- **Convergence**: this reflects the model’s confidence in detecting a face and predicting eye movements accurately.
- **Face confidence**: this reflects how confidently the model detected the face in the image.

These measures are useful because webcam eye-tracking data can vary greatly across participants and trials.

### From separate files to one dataset

To analyze Gorilla eye-tracking data, the separate trial files must be merged into a single dataset. This step creates a unified file in which gaze data from all trials can be analyzed together.

During this process, preprocessing usually involves:

- standardizing column names
- combining files across trials
- keeping only the rows that contain actual gaze predictions
- selecting the relevant screen or screens if multiple screens were tracked
- mapping core variables such as subject, trial, time, and gaze coordinates

This step is essential because later analyses depend on having a consistent and clearly structured dataset.

### Why column mapping matters

Different platforms may name their columns differently. For this reason, the preprocessing step must clearly identify which columns correspond to:

- subject
- trial
- time
- x-coordinate
- y-coordinate

This makes the workflow more flexible and helps prepare the data for later analysis.

### A practical note

The preprocessing steps need to be followed in order. One reason is that column names may be changed during earlier stages. If a later step fails, one possible reason is that the expected column names have not yet been created.


---



> **Tip for downloading eye-tracking data from the GitHub repository**
>
> If you want to download a folder such as the eye-tracking data from `jgeller112/L2_VWP_Webcam`, you can use the browser-based `github.dev` editor:
>
> 1. Open the repository on GitHub.
> 2. Press `.` on your keyboard to launch the `github.dev` editor in the browser.
> 3. In the left explorer pane, right-click the folder you want.
> 4. Choose **Download** from the menu.
>
> This method works best in Chrome or other Chromium-based browsers.






---






## Step 1: Load packages

Before starting the analysis, make sure that all required packages are installed and loaded. This step prepares the R environment for the later stages of the workflow. If a package is missing or not loaded properly, some of the analysis code will not run.

### Main package

The key package in this workflow is **webgazeR**. It provides functions for preparing and analyzing webcam eye-tracking data.

### Supporting packages

Several additional packages are also needed. They are used for:

- data wrangling
- relative file paths
- table formatting
- cleaning column names
- reading Excel files
- plotting and visualization
- permutation-based analyses

### R code

Copy the following code into RStudio.

### R code

Copy the following code into RStudio.

```r
install.packages("remotes")

install.packages(c(
  "tidyverse",
  "here",
  "tinytable",
  "janitor",
  "ggokabeito",
  "flextable",
  "permuco",
  "permutes",
  "foreach",
  "cowplot",
  "gt",
  "gtsummary",
  "knitr",
  "optimx",
  "rix",
  "readxl",
  "geomtextpath"
))

install.packages(
  "webgazeR",
  repos = c("https://jgeller112.r-universe.dev", "https://cloud.r-project.org")
)

library(remotes)
library(webgazeR)
library(tidyverse)
library(here)
library(tinytable)
library(janitor)
library(ggokabeito)
library(flextable)
library(permuco)
library(permutes)
library(foreach)
library(cowplot)
library(gt)
library(gtsummary)
library(knitr)
library(optimx)
library(rix)
library(readxl)
library(geomtextpath)
```



---




## Step 2: Reading in data

At this stage, the goal is to import **both types of Gorilla data**:

1. **behavioral, trial-level data**
2. **eye-tracking data**

Both are necessary. The behavioral data describe what happened on each trial, while the eye-tracking data record where the participant looked over time.

### Behavioral, trial-level data

The behavioral data are stored in `.csv` files in the `data/L2` folder. In this study, there are two files because two versions of the task were used.

These files contain trial metadata such as:

- which pictures were shown
- which object was the target
- reaction times
- audio presentation times
- which object the participant clicked

The two files (`data_exp_196386-v5_task-scf6.csv` and `data_exp_196386-v6_task-scf6.csv`) are read into R and then combined into a single object. This produces one dataset containing all behavioral trial information.

### Eye-tracking data

The eye-tracking data are stored separately in the `data/L2/raw` folder. Gorilla saves these data **one file per trial**, so the raw eye-tracking output consists of many separate files.

These files include information such as:

- participant ID
- time since trial onset
- X and Y gaze coordinates
- convergence
- face confidence
- AOI screen-coordinate information

Because the raw folder may also contain calibration files, those files need to be excluded before merging.

### Why merging is needed

Since Gorilla saves eye-tracking data **trial by trial**, the separate raw files must be merged into one dataset before analysis. In this workflow, that is done with `merge_webcam_files()` from **webgazeR**.

This function:

- reads trial-level raw files from a folder
- standardizes column names
- combines the files into one dataset
- keeps only rows containing gaze predictions
- allows the user to specify which columns correspond to subject, trial, time, and gaze coordinates
- supports filtering by screen index when needed

### A practical note

The steps in the workflow should be followed in order. If later code produces an error, one possible reason is that the expected column names have not yet been created by earlier steps.

### R code

Copy the following code into RStudio.

```r
# ----------------------------
# 1. Read behavioral data
# ----------------------------

L2_1 <- read_csv(here("data", "L2", "data_exp_196386-v5_task-scf6.csv"))
L2_2 <- read_csv(here("data", "L2", "data_exp_196386-v6_task-scf6.csv"))

L2_data <- rbind(L2_1, L2_2)

# ----------------------------
# 2. List raw eye-tracking files
# ----------------------------

vwp_files_L2 <- list.files(
  here("data", "L2", "raw"),
  full.names = TRUE,
  pattern = "\\.(csv|xlsx)$"
) %>%
  discard(~ grepl("calibration", .x))

# ----------------------------
# 3. Merge raw eye-tracking files
# ----------------------------

setwd(here("data", "L2", "raw"))

edat_L2 <- merge_webcam_files(
  vwp_files_L2,
  screen_index = 4,
  col_map = list(
    subject = "participant_id",
    trial   = "spreadsheet_row",
    time    = "time_elapsed",
    x       = "x_pred_normalised",
    y       = "y_pred_normalised"
  ),
  kind = "gorilla"
)

```

> **What `merge_webcam_files()` does**
>
> In Gorilla, eye-tracking data are saved **one file per trial**. Before analysis, these many raw trial files need to be merged into a single dataset. The `merge_webcam_files()` function in **webgazeR** is designed for this purpose.
>
> This function reads all trial-level files from a folder and combines them into one tibble or data frame. It can work with different file formats, including `.csv`, `.tsv`, and `.xlsx`.
>
> **What the function does automatically**
>
> - standardizes column names
> - binds all trial files together
> - keeps only the rows that contain actual eye-tracking predictions
> - filters the data by screen index when needed
> - prepares key variables for later analysis
>
> In practice, this means the function helps turn many separate Gorilla trial files into one analysis-ready eye-tracking dataset.
>
> **Important arguments**
>
> - `vwp_files_L2`  
>   the list of raw eye-tracking files to be merged
>
> - `screen_index`  
>   specifies which screen or screens should be kept. This is useful when gaze data were collected across more than one screen.   
> In the current study, the 4th screen in the Gorilla experiment is the critical screen, where gaze data are stored.
>
> - `col_map`  
>   tells the function which columns in the raw files correspond to the key variables needed for analysis:
>   - subject
>   - trial
>   - time
>   - x-coordinate
>   - y-coordinate
>
> - `kind`  
>   specifies the platform format of the raw data. In this workflow, the value is `"gorilla"`.
>
> **Why column mapping matters**
>
> A major strength of `merge_webcam_files()` is that it does not assume every dataset uses the same column names. By explicitly mapping the important columns, the function becomes more flexible and easier to adapt across datasets and platforms.
>
> **A practical note**
>
> Before using `merge_webcam_files()`, make sure the working directory points to the folder where the raw eye-tracking files are stored. Also, follow the preprocessing steps in order, since later steps may depend on the standardized column names created here.


---






## Step 3: Exclusion criteria

Before merging the behavioral and eye-tracking datasets, the study applied several exclusion criteria to remove low-quality data. These criteria were used to improve the reliability of both the gaze measures and the behavioral results.

Participants were excluded if they met any of the following conditions:

1. **Failed calibration**
   - Participants were excluded if they completed **fewer than 100 trials**.
   - This threshold was used because it indicated that they had not successfully completed enough calibration stages during the experiment.
   - Good calibration is essential because poor calibration reduces the spatial accuracy of gaze estimates.

2. **Low behavioral accuracy**
   - Participants were excluded if their accuracy was **below 80%**.
   - Low accuracy may suggest inattention, misunderstanding of the task, or random responding.
   - Because of this, low behavioral accuracy can also signal poor-quality eye-tracking data.

3. **Low sampling rate**
   - Participants were excluded if their sampling rate was **below 5 Hz** (a sample every 200 ms).
   - A very low sampling rate means that too few gaze samples were collected.
   - This weakens temporal precision and makes gaze measures less reliable.

4. **Too much off-screen data**
   - Participants were excluded if **more than 30%** of their gaze samples fell outside the display area.
   - Excessive off-screen data usually suggests poor gaze tracking.
   - Common causes include head movement, poor lighting, or failure of face detection.

At the trial level, the study also removed **incorrect trials** and **trials with sampling rates below 5 Hz**.

### Cleaning the behavioral trial-level data

The first step in exclusion is to create a cleaned version of the behavioral dataset. In the study, this cleaned object is called `eye_behav_L2`.

The goal of this step is to:

- keep only the useful behavioral columns
- keep only the rows corresponding to actual response events
- rename important variables into a cleaner and more analysis-friendly format
- convert key variables into the right data types

### R code

```r

eye_behav_L2 <- L2_data %>%  janitor::clean_names() %>% # Select specific columns to keep in the dataset 
  dplyr::select(participant_private_id, correct, tlpic, trpic, blpic, brpic, condition,eng_targetword, targetword, typetl, typetr, typebl, typebr, zone_name,zone_type, reaction_time, spreadsheet_row, response, screen_name) %>% # Filter the rows where ’Zone.Type’ equals "response_button_image" 
  # participants clicked on the preview screen so now need to filter based on screen. 
  dplyr::filter(screen_name == "VWP", zone_type == "response_button_image") %>% 
  # Rename columns for easier use and readability 
  dplyr::rename( 
    TL = tlpic, # Rename ’tlpic’ to ’TL’ 
    TR = trpic, # Rename ’trpic’ to ’TR’ 
    BL = blpic, # Rename ’blpic’ to ’BL’ 
    BR = brpic, # Rename ’brpic’ to ’BR’ 
    targ_loc = zone_name, # Rename ’zone_name’ to ’targ_loc’ 
    subject = participant_private_id, # Rename ’participant_private_id’ to ’subject’ 
    trial = spreadsheet_row, # Rename ’spreadsheet_row’ to ’trial’ 
    acc = correct, # Rename ’correct’ to ’acc’ (accuracy) 
    RT = reaction_time # Rename ’reaction_time’ to ’RT’ 
    ) %>% 
  # Convert the ’RT’ (Reaction Time) column to numeric type 
  dplyr::mutate(RT = as.numeric(RT), subject = as.factor(subject), trial = as.factor(trial))


  ```

  ### What this code does

This code is a **data-cleaning pipeline** for the behavioral dataset `L2_data`. It creates a cleaner object called `eye_behav_L2` that is ready for later exclusion, merging, and analysis.

More specifically, it:

- standardizes the column names
- keeps only the variables needed for the study
- keeps only the rows representing the actual image response in the VWP task
- renames important variables to make them easier to read
- converts some variables into the correct format for later analysis

### Step-by-step explanation

**`janitor::clean_names()`**

This standardizes the column names so they are easier to work with in R.

For example, it typically:

- converts names to lowercase
- replaces spaces with underscores
- removes inconsistent formatting

This makes the dataset easier to handle in later steps.

**`dplyr::select(...)`**

This keeps only the columns needed for the analysis.

The selected columns include:

- participant ID
- trial accuracy
- picture positions
- condition labels
- target words
- response information
- reaction time
- trial number
- screen name

This reduces clutter and focuses the dataset on the variables that matter.

**`dplyr::filter(screen_name == "VWP", zone_type == "response_button_image")`**

This keeps only rows that belong to the main visual world paradigm task and the actual image response event.

This is important because Gorilla files may contain many other rows, such as setup events, preview events, or audio events. Here, the goal is to keep only the rows representing the participant’s image choice in the VWP task.

**`dplyr::rename(...)`**

This renames several columns to make them shorter and clearer.

For example:

- `participant_private_id` becomes `subject`
- `spreadsheet_row` becomes `trial`
- `correct` becomes `acc`
- `reaction_time` becomes `RT`
- `tlpic` to `TL`
- `trpic` to `TR`
- `blpic` to `BL`
- `brpic` to `BR`

This makes the dataset easier to read and also helps keep names consistent with the eye-tracking data.

**`dplyr::mutate(...)`**

This changes variable types where needed.

Specifically:

- `RT` is converted to numeric
- `subject` is converted to a factor
- `trial` is converted to a factor

These conversions prepare the dataset for later merging and analysis.



---




> **Quick note on the different data objects**
>
> It is easy to confuse the file names and data objects in this workflow, so keep the following distinction in mind:
>
> - `L2_data` = the **behavioral, trial-level dataset**, created by combining the two Gorilla `.csv` files
> - `edat_L2` = the **eye-tracking dataset**, created by merging the many raw Gorilla trial files
> - `eye_behav_L2` = the **cleaned behavioral dataset**, prepared from `L2_data` for later merging
>
> In other words, `L2_data` and `edat_L2` come from **different source files** and are created separately. Later, the cleaned behavioral data (`eye_behav_L2`) can be aligned with the eye-tracking data for further analysis.


---




### What these three data objects look like
At this stage, it is helpful to compare the three main data objects side by side. Although they are related, they serve different purposes in the workflow.     


**1. `L2_data`**

```text
1. Event Index
2. UTC Timestamp
3. UTC Date and Time
4. Local Timestamp
5. Local Timezone
6. Local Date and Time
7. Experiment ID
8. Experiment Version
9. Tree Node Key
10. Repeat Key
11. Schedule ID
12. Participant Public ID
13. Participant Private ID
14. Participant Starting Group
15. Participant Status
16. Participant Completion Code
17. Participant External Session ID
18. Participant Device Type
19. Participant Device
20. Participant OS
21. Participant Browser
22. Participant Monitor Size
23. Participant Viewport Size
24. Checkpoint
25. Room ID
26. Room Order
27. Task Name
28. Task Version
29. counterbalance-2nfr
30. branch-i39d
31. branch-gwtr
32. branch-9h9t
33. checkpoint-o7ee
34. checkpoint-6s7s
35. branch-ktz5
36. branch-hxbs
37. Spreadsheet
38. Spreadsheet Name
39. Spreadsheet Row
40. Trial Number
41. Screen Number
42. Screen Name
43. Zone Name
44. Zone Type
45. Reaction Time
46. Reaction Onset
47. Response Type
48. Response
49. Attempt
50. Correct
51. Incorrect
52. Dishonest
53. X Coordinate
54. Y Coordinate
55. Timed Out
56. randomise_blocks
57. randomise_trials
58. display
59. ANSWER
60. tlpic
61. trpic
62. blpic
63. brpic
64. soundfile
65. eng_targetword
66. targetword
67. wordtl
68. wordtr
69. wordbl
70. wordbr
71. typetl
72. typetr
73. typebl
74. typebr
75. condition
76. wordsetcode
77. conditioncode
78. subjectnum
```

**2. `edat_L2`**

edat_L2 is the merged eye-tracking dataset created from the many raw Gorilla trial files. It is much smaller in terms of the number of columns because it keeps only the eye-tracking prediction data needed for analysis.

```
1. subject
2. trial
3. time
4. x
5. y
6. screen_index
7. type
8. face_conf
9. convergence
```

These columns record who the participant is, which trial the sample belongs to, when the sample occurred, the predicted gaze position, and some indicators of tracking quality.

**3. `eye_behav_L2`**

eye_behav_L2 is the cleaned behavioral dataset created from L2_data. It keeps only the columns needed for analysis and renames them into a more compact and consistent format.

```
1. subject
2. acc
3. TL
4. TR
5. BL
6. BR
7. condition
8. eng_targetword
9. targetword
10. typetl
11. typetr
12. typebl
13. typebr
14. targ_loc
15. zone_type
16. RT
17. trial
18. response
19. screen_name
```


This cleaned version is easier to work with because it removes unnecessary metadata and uses names that better match the eye-tracking workflow.

**How they relate to each other**

These three objects are related, but they are not the same.

* `L2_data` is the raw behavioral dataset
* `edat_L2` is the merged eye-tracking dataset
* `eye_behav_L2` is the cleaned behavioral dataset

A useful way to think about them is:

* `L2_data` tells you what happened in each trial
* `edat_L2` tells you where the participant looked during each trial
* `eye_behav_L2` prepares the behavioral side so that it can later be aligned more easily with the eye-tracking side

---






### Audio onset

In webcam-based experiments, **audio onset is not perfectly consistent across participants**. Because the study runs in the browser, the exact moment when the audio actually begins can vary from one participant to another. This means that the researcher should not assume that audio starts at exactly the same time on every trial.

#### Why audio onset matters

This matters because many eye-tracking analyses are time-locked to the spoken stimulus. If audio starts later for one participant than for another, then the timing of gaze responses may be misaligned unless this delay is taken into account.

For this reason, Gorilla’s advanced audio features are useful. When enabled during experiment design, Gorilla can record information such as:

- when audio playback was requested
- when the audio actually played
- when the audio ended

In this workflow, the most important value is the moment when the audio was actually triggered in the experiment.

### How audio onset is extracted

The study extracts audio onset information from the behavioral dataset `L2_data`. It does this by selecting rows where:

- `zone_type` equals `content_web_audio`
- `response` equals `AUDIO PLAY EVENT FIRED`

These rows indicate the point at which the audio playback event was triggered. The extracted timing value is stored in a new column called `RT_audio`.

This variable is useful later because it can be used to correct for audio delays when aligning eye movements with the spoken stimulus.

#### R code

```r

audio_rt_L2 <- L2_data %>%
  janitor::clean_names() %>%
  dplyr::select(
    participant_private_id,
    zone_type,
    spreadsheet_row,
    reaction_time,
    response
  ) %>%
  dplyr::filter(
    zone_type == "content_web_audio",
    response == "AUDIO PLAY EVENT FIRED"
  ) %>%
  distinct() %>%
  dplyr::rename(
    subject = participant_private_id,
    trial = spreadsheet_row,
    RT_audio = reaction_time,
    Fired = response
  ) %>%
  select(-zone_type) %>%
  mutate(RT_audio = as.numeric(RT_audio))

# merge the audio Rt data to the trial level object  
trial_data_rt_L2 <- merge(eye_behav_L2, audio_rt_L2, by=c("subject", "trial"))

  ```

**What this code does**

This code creates a new dataset called `audio_rt_L2` that contains the audio-onset timing information needed for later analysis.

More specifically, it:

* cleans the column names
* keeps only the columns needed for audio onset
* filters the data to retain only audio playback events
* removes duplicate rows
* renames the main variables into a cleaner format
* converts the audio reaction-time variable into numeric form

Step-by-step explanation

**`janitor::clean_names()`**

This standardizes the column names so they are easier to work with in R.

**`dplyr::select(...)`**

This keeps only the columns needed for the audio-onset step:

* participant ID
* zone type
* trial number
* reaction time
* response

**`filter(zone_type == "content_web_audio", response == "AUDIO PLAY EVENT FIRED")`**

This keeps only the rows that mark the moment when the audio playback event was fired.

These are the rows that tell us when the audio was actually triggered.

**`distinct()`**

This removes duplicate rows if the same audio event appears more than once.

**`rename(...)`**

This gives the variables shorter and clearer names:

* `participant_private_id` becomes `subject`
* `spreadsheet_row` becomes `trial`
* `reaction_time` becomes `RT_audio`
* `response` becomes `Fired`

**`select(-zone_type)`**

This removes `zone_type` after it has already been used for filtering.

**`mutate(RT_audio = as.numeric(RT_audio))`**

This converts the audio timing variable into numeric format so it can be used later in timing corrections.

A practical note

Not every trial will necessarily contain a valid audio playback event. In browser-based experiments, audio may fail to play on some trials depending on the participant’s browser settings or autoplay restrictions. This is something the experimenter cannot fully control.

For this reason, when using Gorilla or another browser-based platform, it is important to:

* enable the recording of advanced audio features during experiment design
* extract audio onset information when possible
* acknowledge audio delay as a source of variability in the experiment



---





### Trial removal

After extracting audio onset information, the next step is to check whether participants completed enough trials to be included in the analysis.

#### Why trial removal is needed

In this study, participants who failed calibration too often did not complete enough usable trials. As a result, the researchers removed participants with **fewer than 100 trials**.

The reasoning is straightforward:

- repeated calibration failure reduces data quality
- too few completed trials make the dataset less reliable
- participants with very small numbers of trials may not provide enough data for stable analysis

The authors note that there is no single universal rule for this decision. Trial-removal criteria depend on the design of the study, and researchers should ideally **pre-register** such criteria in advance.

#### Counting the number of trials per participant

The first step is to count how many unique trials each participant completed.

#### R code

```r
edatntrials_L2 <- trial_data_rt_L2 %>%
  dplyr::group_by(subject) %>%
  dplyr::summarise(ntrials = length(unique(trial)))
```

**What this code does**

This code creates a summary table called `edatntrials_L2`. For each participant, it calculates the number of unique trials they completed.

The result is a participant-level summary with:

* subject
* ntrials

This makes it easy to identify participants who fall below the required minimum.

Step-by-step explanation

`group_by(subject)`

This groups the dataset by participant, so the calculation is carried out separately for each person.

`summarise(ntrials = length(unique(trial)))`

This counts the number of unique trial IDs for each participant and stores the result in a new variable called ntrials.

Using `unique(trial)` is important because it avoids double-counting repeated rows from the same trial.


**Removing participants with too few trials**

Once the number of completed trials has been calculated, participants with fewer than 100 trials can be excluded from the dataset.

Use the following line:

```r

#remove participants with less than 100 trials from the analysis
edatntrials_bad_L2 <- edatntrials_L2 %>%
  dplyr::filter(ntrials < 100)
#this function is not included in Geller et al. (2025).

trial_data_rt_L2 <- trial_data_rt_L2 %>%
  dplyr::filter(!(subject %in% edatntrials_bad_L2$subject))

```



---


### Low accuracy

Another exclusion step in the workflow is based on **behavioral accuracy**. The goal here is to make sure that the remaining participants were paying attention and understood the task.

In this study, the criterion was that participants should have **mean accuracy above 80%**. After that, only **correct trials** were kept for the fixation analysis.

**Why accuracy matters**

Low accuracy can be a warning sign that a participant:

- was not fully attentive
- misunderstood the task
- responded randomly

Because of this, low behavioral accuracy may also suggest that the eye-tracking data from that participant are less reliable.

**R code**

```r
# Calculate mean accuracy per subject and keep subjects above 80%
subject_mean_acc_L2 <- trial_data_rt_L2 %>%
  dplyr::group_by(subject) %>%
  dplyr::summarise(mean_acc = mean(acc, na.rm = TRUE)) %>%
  dplyr::filter(mean_acc > 0.8)

# Join the subject-level accuracy back to the main dataset
# and keep only correct trials
trial_data_acc_clean_L2 <- trial_data_rt_L2 %>%
  dplyr::inner_join(subject_mean_acc_L2, by = "subject") %>%
  dplyr::filter(acc == 1) # only use accurate responses for fixation analysis

  ```

**What this code does**

This code performs two related filtering steps.

First, it identifies participants whose average accuracy is above 80%. Second, it keeps only the correct trials from those participants.

The result is a new dataset called `trial_data_acc_clean_L2`.

**Step-by-step explanation**

`group_by(subject)`

This groups the data by participant so that accuracy can be calculated separately for each person.

`summarise(mean_acc = mean(acc, na.rm = TRUE))`

This computes the mean accuracy for each participant and stores it in a new variable called `mean_acc`.

Because `acc` is coded at the trial level, taking the mean gives the participant’s overall accuracy rate.

`filter(mean_acc > 0.8)`

This keeps only participants whose mean accuracy is above 80%.

These are the participants who meet the study’s accuracy criterion.

`inner_join(subject_mean_acc_L2, by = "subject")`

This joins the participant-level accuracy summary back to the trial-level dataset.

As a result, only the participants who passed the accuracy threshold remain in the dataset.

`filter(acc == 1)`

This keeps only the correct trials.

The study uses this step because the fixation analysis is based only on trials where the participant responded correctly.



---


### RTs

Reaction time (RT) data are often treated differently across studies, and there is ongoing debate about the best way to handle them. Because of this, the tutorial does not apply any additional exclusion or transformation to RTs at this stage.

**Main point**

In this workflow, **RTs are left untouched**.

That means:

- no RT-based trimming is applied
- no RT outliers are removed
- no RT transformation is carried out at this stage

#### Why this decision is made

The treatment of RT data depends heavily on the research question, the task, and the researcher’s analytic choices. Rather than imposing one fixed approach, the tutorial leaves this decision to the researcher.



> **Brief note on treating RTs in psycholinguistics**
>
> In psycholinguistics, there is no single standard way to handle reaction time (RT) data. Common approaches include:
>
> - **keeping raw RTs** when the analysis is mainly descriptive
> - **excluding incorrect trials** before analyzing RTs
> - **trimming extreme values**, for example by removing very short or very long responses
> - **using participant- or item-based cutoffs**, such as removing RTs beyond a set number of standard deviations from the mean
> - **log-transforming RTs** to reduce skewness
> - **analyzing RTs with mixed-effects models**, which are now common in psycholinguistic research
>
> In many psycholinguistic datasets, RTs are positively skewed, so researchers often inspect the distribution first and then decide whether trimming or transformation is needed. The best approach depends on the task, the research question, and the analysis plan.


---



### Sampling rate

Webcam eye-tracking data do not usually have a perfectly constant sampling rate. Unlike most commercial eye-trackers, webcams often produce data that are more variable across participants and across trials. Because of this, sampling rate needs to be checked as part of data exclusion.

**Why sampling rate matters**

A low sampling rate means that too few gaze samples were collected over time. This reduces temporal precision and can make the eye-tracking data less reliable. In this workflow, values below **5 Hz** are treated as problematic.

**Calculating sampling rate**

The function `analyze_sampling_rate()` is used to calculate sampling rates for the eye-tracking dataset `edat_L2`. It calculates sampling rate at both the **participant level** and the **trial level**.

It also provides overall summary statistics, such as:

- the overall mean or median sampling rate
- the standard deviation of sampling rates

In the study, the reported sampling rate ranged from **5 to 35 Hz**, with a **median of 21.56 Hz** and a **standard deviation of 7.44**.

**R code**

```r
# Step 1: Calculate participant-level and trial-level sampling rates
samp_rate_L2 <- analyze_sampling_rate(
  edat_L2,
  summary_stat = "Median"
)

# Step 2: Add sampling-rate information to the cleaned trial-level dataset
trial_data_L2 <- merge(
  trial_data_acc_clean_L2,
  samp_rate_L2,
  by = c("subject", "trial")
)

# Step 3: Remove low-quality data with sampling rates below 5 Hz
filter_edat_L2 <- filter_sampling_rate(
  trial_data_L2,
  threshold = 5,
  action = "remove",
  by = "both"
)
```


---



### Out-of-bounds gazes

Another important exclusion step is to check whether any gaze points fall **outside the screen area**. These points are treated as unreliable because they suggest that the gaze estimate does not correspond to a valid on-screen location.

**Why out-of-bounds gazes matter**

In webcam eye-tracking, gaze estimates can sometimes fall beyond the visible display area. This may happen because of:

- head movement
- poor lighting
- loss of face detection
- instability in gaze prediction

If too many gaze points fall outside the screen, the quality of the eye-tracking data becomes questionable.

**Using `gaze_oob()`**

The function `gaze_oob()` is used to identify and optionally remove out-of-bounds gaze points. In this workflow, the screen size is set to `c(1, 1)` because Gorilla uses **standardized coordinates**.

When `remove = TRUE`, the function applies an **outer-edge filtering** method to remove these problematic gaze points.

**R code**

```r
oob_data_L2 <- gaze_oob(
  data = edat_L2,
  subject_col = "subject",
  trial_col = "trial",
  x_col = "x",
  y_col = "y",
  screen_size = c(1, 1),
  remove = TRUE
)

```

**What this code does**

This code checks the eye-tracking dataset for gaze points that fall outside the screen boundaries and removes them.

The function also returns several useful outputs, including:

* a summary of out-of-bounds gaze points
* missingness by subject
* missingness by trial
* a cleaned dataset with problematic rows removed

The cleaned dataset is stored inside the returned object and can be used for the next exclusion step.

**Step-by-step explanation**

`data = edat_L2`

This specifies the eye-tracking dataset to be checked.

`subject_col = "subject"`

This tells the function which column identifies participants.

`trial_col = "trial"`

This tells the function which column identifies trials.

`x_col = "x" and y_col = "y"`

These specify the columns containing the gaze coordinates.

`screen_size = c(1, 1)`

This defines the screen boundary. Here, `1,1` is used because Gorilla exports standardized screen coordinates.

`remove = TRUE`

This tells the function to remove out-of-bounds gaze points rather than simply report them.


**Filtering subjects and trials with too much missing data**

After removing out-of-bounds gazes, the next step is to remove participants or trials with too much missing data. In this workflow, the suggested threshold is 30%.

```r
filter_oob <- oob_data_L2$data_clean %>%
  dplyr::filter(
    trial_missing_percentage <= 30,
    subject_missing_percentage <= 30
  )

```


**What this code does**

This code takes the cleaned dataset returned by gaze_oob() and keeps only the rows where:

* trial-level missingness is 30% or less
* subject-level missingness is 30% or less

This removes participants and trials with excessive data loss.

**A practical note**

When copying the code into R, use <= rather than the typographic symbol ≤.

Also note that the 30% threshold is only a suggested cutoff in this example. It is not a universal rule, and different studies may justify different thresholds.




---



### Convergence and confidence

Another important quality-control step is to filter the eye-tracking data based on **convergence** and **face confidence**. These two variables help identify rows where the gaze estimate is less reliable.

**Why convergence and face confidence matter**

The Gorilla eye-tracking output includes two useful quality indicators:

- `convergence`
- `face_conf`

Both range from **0 to 1**, but they are interpreted differently.

**`convergence`**

The `convergence` variable reflects how well the model converged when estimating gaze position and detecting a face.

- lower values indicate **better convergence**
- values **below 0.5** are typically treated as acceptable

So for `convergence`, smaller values are better.

**`face_conf`**

The `face_conf` variable reflects how confidently the algorithm detected a face in the frame.

- higher values indicate **better face detection**
- values **at or above 0.5** are typically treated as acceptable

So for `face_conf`, larger values are better.

**Filtering the eye-tracking data**

In this workflow, the eye-tracking data are filtered so that only rows with:

- `convergence <= 0.5`
- `face_conf >= 0.5`

are kept.

The cleaned eye-tracking dataset is saved as `edat_1_L2`.

**R code**

```r
edat_1_L2 <- filter_oob %>%
  dplyr::filter(
    convergence <= 0.5,
    face_conf >= 0.5
  )
  ```


**What this code does**

This code filters the eye-tracking dataset to remove rows with:

* poor convergence
* low face confidence

The result is a cleaner eye-tracking dataset that should contain more reliable gaze estimates.

**Step-by-step explanation**

`filter_oob`

This is the input dataset from the previous preprocessing step, after out-of-bounds gazes and excessive missingness have already been handled.

`dplyr::filter(convergence <= 0.5, face_conf >= 0.5)`

This keeps only rows that satisfy both quality criteria:

* convergence is good enough
* face detection is confident enough

Rows that fail either condition are removed.

Why this step matters

Even after removing out-of-bounds gazes, some eye-tracking rows may still be unreliable because the model was not confident in the gaze estimate or in face detection. Filtering on convergence and face_conf adds another layer of quality control before the eye-tracking data are merged with the behavioral data.

**Combining eye-tracking and trial-level data**

After cleaning the eye-tracking data, the next step is to combine them with the behavioral trial-level data. In this workflow, the cleaned eye-tracking data are merged with the cleaned behavioral data, and the result is stored in dat_L2.


```r
dat_L2 <- merge(edat_1_L2, filter_edat_L2)
```

**What this code does**

This code merges the cleaned eye-tracking data with the corresponding behavioral data. The resulting dataset includes both:

* gaze information from the eye-tracking side
* trial information from the behavioral side

This combined dataset can then be used in later stages of preprocessing and analysis.



---








### Areas of Interest (AOIs)

In this step, we convert raw gaze coordinates into meaningful looking measures. The raw eye-tracking data tell us where the participant looked on the screen using `x` and `y` coordinates. However, for a visual world paradigm, we usually want to know whether the participant looked at the **target**, the **cohort competitor**, or the **unrelated distractors**.

The AOI procedure has three main goals:

1. identify where each stimulus type appeared on each trial
2. assign each gaze sample to a screen location
3. recode gaze samples as looks to the target, cohort, or unrelated items

Because images are randomized across screen locations, we cannot simply say “top left = target” or “bottom right = cohort.” The meaning of each location changes from trial to trial.



**Step 1: Match conditions with screen locations**

The first step is to create new columns that identify which image belongs to each condition.

The relevant conditions are:

- `Target`
- `Unrelated`
- `Unrelated2`
- `Cohort`

The original columns `typetl`, `typetr`, `typebl`, and `typebr` tell us what type of item appeared in each screen position. The columns `TL`, `TR`, `BL`, and `BR` tell us which image appeared in each position.

```r
dat_L2 <- dat_L2 %>%
  dplyr::mutate(
    Target = dplyr::case_when(
      typetl == "target" ~ TL,
      typetr == "target" ~ TR,
      typebl == "target" ~ BL,
      typebr == "target" ~ BR,
      TRUE ~ NA_character_
    ),
    Unrelated = dplyr::case_when(
      typetl == "unrelated1" ~ TL,
      typetr == "unrelated1" ~ TR,
      typebl == "unrelated1" ~ BL,
      typebr == "unrelated1" ~ BR,
      TRUE ~ NA_character_
    ),
    Unrelated2 = dplyr::case_when(
      typetl == "unrelated2" ~ TL,
      typetr == "unrelated2" ~ TR,
      typebl == "unrelated2" ~ BL,
      typebr == "unrelated2" ~ BR,
      TRUE ~ NA_character_
    ),
    Cohort = dplyr::case_when(
      typetl == "cohort" ~ TL,
      typetr == "cohort" ~ TR,
      typebl == "cohort" ~ BL,
      typebr == "cohort" ~ BR,
      TRUE ~ NA_character_
    )
  )

View(dat_L2)
````

**What this code does**

This code checks each screen position and asks: “Which image was the target? Which image was the cohort? Which images were unrelated?”

For example, if `typetr == "target"`, then the target image appeared in the top-right position, so the value of `TR` is copied into the new `Target` column.

After this step, the dataset contains new columns showing the image associated with each condition.



**Step 2: Find the screen location of each condition**

After we know which image belongs to each condition, we need to find where that image appeared on the screen.

This step creates four new location columns:

* `targ_loc`
* `cohort_loc`
* `unrelated_loc`
* `unrelated2_loc`

These columns tell us whether the target, cohort, or unrelated item appeared in `TL`, `TR`, `BL`, or `BR`.

```r
# The original code in Geller et al. (2025) may not work directly
# in some R sessions because find_location() needs row-wise input.
#
# Original logic:
# dat_colnames_L2 <- dat_L2 %>%
#   dplyr::mutate(
#     targ_loc = find_location(c(TL = TL, TR = TR, BL = BL, BR = BR), Target),
#     cohort_loc = find_location(c(TL = TL, TR = TR, BL = BL, BR = BR), Cohort),
#     unrelated_loc = find_location(c(TL = TL, TR = TR, BL = BL, BR = BR), Unrelated),
#     unrelated2_loc = find_location(c(TL = TL, TR = TR, BL = BL, BR = BR), Unrelated2)
#   ) %>%
#   dplyr::ungroup()

# Revised code
dat_colnames_L2 <- dat_L2 %>%
  dplyr::ungroup() %>%
  dplyr::rowwise() %>%
  dplyr::mutate(
    targ_loc = webgazeR::find_location(
      c(TL = TL, TR = TR, BL = BL, BR = BR),
      Target
    ),
    cohort_loc = webgazeR::find_location(
      c(TL = TL, TR = TR, BL = BL, BR = BR),
      Cohort
    ),
    unrelated_loc = webgazeR::find_location(
      c(TL = TL, TR = TR, BL = BL, BR = BR),
      Unrelated
    ),
    unrelated2_loc = webgazeR::find_location(
      c(TL = TL, TR = TR, BL = BL, BR = BR),
      Unrelated2
    )
  ) %>%
  dplyr::ungroup()

# Check whether the location columns were created successfully
table(dat_colnames_L2$targ_loc, useNA = "ifany")
table(dat_colnames_L2$cohort_loc, useNA = "ifany")
table(dat_colnames_L2$unrelated_loc, useNA = "ifany")
table(dat_colnames_L2$unrelated2_loc, useNA = "ifany")

View(dat_colnames_L2)
```

**Why `rowwise()` is needed**

The function `find_location()` works one row at a time. It compares one image with the four possible screen positions and returns the matching location.

Without `rowwise()`, R tries to pass a whole column to `find_location()`, which can cause this error:

```text
the condition has length > 1
```

Using `rowwise()` ensures that the function compares values within one trial/sample at a time.

**What this code does**

For each row, the code checks:

* whether the target image is in `TL`, `TR`, `BL`, or `BR`
* whether the cohort image is in `TL`, `TR`, `BL`, or `BR`
* whether each unrelated image is in `TL`, `TR`, `BL`, or `BR`

The result is a dataset where each condition is linked to a screen location.


**Step 3: Define AOIs using the quadrant approach**

Next, we define the four screen regions used for AOI assignment. Because Gorilla uses normalized coordinates, the screen ranges from `0` to `1` on both the x-axis and y-axis.

Here we use the quadrant approach:

| Location |  x range |  y range |
| -------- | -------: | -------: |
| `TL`     | 0 to 0.5 | 0.5 to 1 |
| `TR`     | 0.5 to 1 | 0.5 to 1 |
| `BL`     | 0 to 0.5 | 0 to 0.5 |
| `BR`     | 0.5 to 1 | 0 to 0.5 |

```r
aoi_loc <- data.frame(
  loc  = c("TL", "TR", "BL", "BR"),
  xmin = c(0, 0.5, 0, 0.5),
  ymin = c(0.5, 0.5, 0, 0),
  xmax = c(0.5, 1, 0.5, 1),
  ymax = c(1, 1, 0.5, 0.5)
)
```

**Important note**

The column names in `aoi_loc` must be exactly:

* `loc`
* `xmin`
* `ymin`
* `xmax`
* `ymax`

If the columns are named `AOI`, `x_min`, `x_max`, `y_min`, and `y_max`, the function `assign_aoi()` may return `NA` for all AOI assignments, even when the coordinates are correct.


**Step 4: Assign gaze samples to AOIs**

Now we assign each gaze sample to one of the four screen locations. This uses the gaze coordinates `x` and `y`, together with the AOI boundary table `aoi_loc`.

```r
assign_L2 <- webgazeR::assign_aoi(
  dat_colnames_L2,
  X = "x",
  Y = "y",
  aoi_loc = aoi_loc
)

# Check whether the AOI column was created successfully
table(assign_L2$AOI, useNA = "ifany")
```

**What this code does**

The function `assign_aoi()` checks each gaze sample and asks:

> Does this x-y coordinate fall inside `TL`, `TR`, `BL`, or `BR`?

The output includes a new column called `AOI`. This column uses numeric labels for the screen regions.



**Step 5: Recode numeric AOI labels into readable location labels**

The `assign_aoi()` function gives numeric AOI labels. To make them easier to interpret, we recode them into location labels.

```r
AOI_L2 <- assign_L2 %>%
  dplyr::mutate(
    loc1 = dplyr::case_when(
      AOI == 1 ~ "TL",
      AOI == 2 ~ "TR",
      AOI == 3 ~ "BL",
      AOI == 4 ~ "BR",
      TRUE ~ NA_character_
    )
  )

View(AOI_L2)
```

**What this code does**

This code creates a new column called `loc1`.

* `AOI == 1` becomes `TL`
* `AOI == 2` becomes `TR`
* `AOI == 3` becomes `BL`
* `AOI == 4` becomes `BR`

After this step, each gaze sample has a readable screen-location label.



**Step 6: Label looks to the target, cohort, and unrelated items**

Now we know two things:

1. where the participant looked, stored in `loc1`
2. where each condition appeared, stored in `targ_loc`, `cohort_loc`, `unrelated_loc`, and `unrelated2_loc`

The next step is to compare these two pieces of information. If the gaze location matches the target location, the sample is coded as a target look. If it matches the cohort location, it is coded as a cohort look, and so on.

```r
AOI_L2 <- AOI_L2 %>%
  dplyr::mutate(
    target = dplyr::case_when(
      loc1 == targ_loc ~ 1,
      TRUE ~ 0
    ),
    unrelated = dplyr::case_when(
      loc1 == unrelated_loc ~ 1,
      TRUE ~ 0
    ),
    unrelated2 = dplyr::case_when(
      loc1 == unrelated2_loc ~ 1,
      TRUE ~ 0
    ),
    cohort = dplyr::case_when(
      loc1 == cohort_loc ~ 1,
      TRUE ~ 0
    )
  )

View(AOI_L2)
```

**What this code does**

This code creates binary look variables:

* `1` means the participant looked at that condition
* `0` means the participant did not look at that condition

For example:

* if `loc1 == targ_loc`, then `target = 1`
* otherwise, `target = 0`

This converts screen locations into psychologically meaningful looks.


**Step 7: Convert the AOI data into long format**

At this point, looks to each condition are stored in separate columns:

* `target`
* `cohort`
* `unrelated`
* `unrelated2`

For plotting and later analysis, it is often easier to reshape the data into long format. In long format, the condition name is stored in one column, and the look value is stored in another column.

```r
dat_long_aoi_me_L2 <- AOI_L2 %>%
  dplyr::select(
    subject,
    trial,
    condition,
    target,
    cohort,
    unrelated,
    unrelated2,
    time,
    x,
    y,
    RT_audio
  ) %>%
  tidyr::pivot_longer(
    cols = c(target, unrelated, unrelated2, cohort),
    names_to = "condition1",
    values_to = "Looks"
  )

View(dat_long_aoi_me_L2)
```

**What this code does**

This code creates two important columns:

* `condition1`: the AOI condition, such as `target`, `cohort`, or `unrelated`
* `Looks`: whether that condition was looked at, coded as `1` or `0`

This format is useful for time-course plots and statistical models.



**Step 8: Clean condition codes and align time to audio onset**

The final step in this section is to clean the condition labels and correct the timing of gaze samples.

First, the condition codes are cleaned by removing extra numbers appended to condition labels.

```r
dat_long_aoi_me_comp <- dat_long_aoi_me_L2 %>%
  dplyr::mutate(
    condition = stringr::str_replace(
      condition,
      "TCUU-SPENG\\d*",
      "TCUU-SPENG"
    )
  ) %>%
  dplyr::mutate(
    condition = stringr::str_replace(
      condition,
      "TCUU-SPSP\\d*",
      "TCUU-SPSP"
    )
  ) %>%
  stats::na.omit()

View(dat_long_aoi_me_comp)
```

Then the gaze time is aligned to actual audio onset.

```r
gaze_sub_L2_long <- dat_long_aoi_me_comp %>%
  dplyr::group_by(subject, trial, condition) %>%
  dplyr::mutate(
    time = (time - RT_audio) - 300
  ) %>%
  dplyr::filter(
    time >= -200,
    time < 2000
  ) %>%
  dplyr::ungroup()

View(gaze_sub_L2_long)
```

**What this code does**

This code adjusts the timing of gaze samples.

The new time variable subtracts:

* `RT_audio`, to align gaze time to the actual audio onset
* `300 ms`, to account for:

  * `100 ms` of silence at the beginning of the audio file
  * `200 ms` for oculomotor planning delay

The final dataset keeps gaze samples in the window from **-200 ms to 2000 ms** relative to stimulus onset.

**Important coding note**

In R, use:

```r
time >= -200
```

not:

```text
time ≥ -200
```

The symbol `≥` is a typographic symbol and will cause an R error.

---

**Why this AOI step matters**

This AOI step transforms the eye-tracking data from raw coordinates into interpretable looking measures.

The full logic is:

1. identify which image belongs to each condition
2. identify where each condition appeared on the screen
3. define the AOI boundaries
4. assign each gaze sample to a screen location
5. recode screen locations into looks to target, cohort, and unrelated items
6. reshape the data for plotting and analysis
7. align gaze timing to the audio stimulus

Without AOI assignment, the eye-tracking data remain only x-y coordinates. After AOI assignment, we can ask meaningful questions such as:

* When do participants start looking at the target?
* Do they temporarily look at the cohort competitor?
* How do looks change over time after the spoken word begins?




---






### Downsampling

Downsampling into larger time bins is a common practice in gaze data analysis. It **reduces noise** and creates a **more manageable dataset**, allowing us to focus on broader temporal patterns rather than individual millisecond fluctuations.

- With **research-grade eye-trackers**, downsampling is optional.  
- With **consumer-based webcams**, downsampling is recommended to ensure **consistent bin sizes across participants** (e.g., Slim et al., 2024; Slim & Hartsuiker, 2023).


**Step 1: Downsample gaze data**

The `webgazeR::downsample_gaze()` function allows you to group gaze samples into fixed time intervals and optionally aggregate across variables. Here, we apply it to `gaze_sub_L2_long`:

```r 
# Downsample gaze data
gaze_sub_L2 <- webgazeR::downsample_gaze(
  gaze_sub_L2_long,
  bin.length = 100,       # 100 ms time bins
  timevar = "time",       # variable to base the bins on
  aggvars = c("condition", "condition1", "time_bin") # variables to aggregate over
)
```

**Explanation**

* `bin.length = 100`: creates 100-millisecond time intervals.
* `timevar = "time"`: bins are based on the original gaze time.
* `aggvars`: columns over which gaze measures are aggregated (mean proportion of looks, etc.).
* The result is a simplified dataset showing **proportional gaze patterns** per condition and time bin.


**Step 2: Combine unrelated conditions**

In many experiments, there are two “unrelated” conditions. For plotting **proportions of looks**, we combine them by averaging:

```r
#Combine unrelated conditions
gaze_sub_L2_avg <- gaze_sub_L2 %>%
  group_by(condition, time_bin) %>%
  summarise(
    Fix = mean(Fix[condition1 %in% c("unrelated", "unrelated2")], na.rm = TRUE),
    condition1 = "unrelated",
    .groups = "drop"
  ) %>%
  # Combine with the remaining conditions
  bind_rows(
    gaze_sub_L2 %>% filter(!condition1 %in% c("unrelated", "unrelated2"))
  )
```

**Explanation**

* `Fix = mean(...)` averages the two unrelated conditions.
* The `bind_rows()` step keeps all other conditions intact.
* The resulting dataset is ready for **proportional plots** and visualization.


**Step 3: Include participant-level data (optional)**

If you want to retain **subject identifiers** for trial-level or mixed-effects analyses, include `subject` in the aggregation:

```r
#Include participant-level data (optional)
gaze_sub_L2_id <- webgazeR::downsample_gaze(
  gaze_sub_L2_long,
  bin.length = 100,
  timevar = "time",
  aggvars = c("subject", "condition", "condition1", "time_bin")
)
```

**Why include participant-level data**

* Enables **subject-level analyses** and mixed-effects modeling.
* Preserves trial-level or participant-level variance.
* Allows merging with behavioral measures for each participant.


**Key takeaways**

* Downsampling reduces high-frequency noise and dataset size.
* 100 ms bins are typical for webcam eye-tracking but can be adjusted.
* Combining redundant conditions simplifies proportional plots.
* Including participant-level info allows more detailed statistical modeling.



---





### Upsampling (Optional)

While downsampling reduces temporal resolution, some users may wish to **upsample their gaze data**. Upsampling is common in preprocessing pipelines for pupillometry (Kret & Sjak-Shie, 2018) and has also been applied to webcam-based eye-tracking (Madsen et al., 2021).  

**Why upsample?**

- Standardizes time intervals between samples, producing **uniform temporal spacing**.  
- Increases effective sampling rate (e.g., 250 Hz or 1000 Hz), which can **smooth gaze trajectories** and reduce noise.  
- Useful for aligning gaze data with other high-temporal-resolution measures, such as **EEG**.  


**Upsampling workflow with `webgazeR`**

The `webgazeR` package provides three main functions for upsampling:

1. `upsample_gaze()`: increases the temporal resolution of gaze data.  
2. `smooth_gaze()`: applies an n-point moving average to reduce high-frequency noise.  
3. `interpolate_gaze()`: fills in missing gaze samples using linear interpolation.  

**Example code** (do not run — for demonstration only):

```r id="u3nwrp"
# Upsample gaze to 250 Hz
AOI_upsample <- AOI %>%
  group_by(subject, trial) %>%
  upsample_gaze(
    gaze_cols = c("x", "y"),
    upsample_pupil = FALSE,
    target_hz = 250
  )

# Smooth gaze trajectories using a 5-point moving average
AOI_smooth <- smooth_gaze(
  AOI_upsample,
  n = 5,
  x_col = "x",
  y_col = "y",
  trial_col = "trial",
  subject_col = "subject"
)

# Interpolate missing gaze samples (linear interpolation)
aoi_interp <- interpolate_gaze(
  deduplicated_data,
  x_col = "x_pred_normalised",
  y_col = "y_pred_normalised",
  trial_col = "trial",
  subject_col = "subject",
  time_col = "time"
)
```

**Notes:**

* `upsample_gaze()` requires specifying the columns for `x` and `y` coordinates.
* `smooth_gaze()` reduces high-frequency jitter in the gaze path.
* `interpolate_gaze()` is useful when there are missing gaze samples due to blinking or tracking loss.




---







### Aggregation (Optional)

Aggregation is an optional preprocessing step in gaze data analysis. Its purpose is to **combine gaze samples across conditions, participants, or time bins** to compute summary measures, such as proportions of looks to each condition.  

- If your goal is **time-binned gaze data with binary outcomes preserved**, you can skip aggregation by setting `aggvars = "none"`.  
- This will return a **time-binned column** without averaging across conditions, participants, or trials.



**Step 1: Return trial-level data without aggregation**

```r id="agg1"
# Downsample gaze without aggregation
gaze_sub_id <- webgazeR::downsample_gaze(
  gaze_sub_L2_long,
  bin.length = 100,   # 100 ms time bins
  timevar = "time",
  aggvars = "none"    # do not aggregate over any other variables
)
```

**What this code does**

* Produces **time-binned data** at 100 ms intervals
* Preserves **binary look values** (`0` or `1`) for each gaze sample
* Keeps **trial- and participant-level identifiers** intact


**Step 2: Combine unrelated conditions**

If your experiment has two unrelated conditions (`unrelated` and `unrelated2`), we combine them into a single `unrelated` category for simplicity:

```r id="agg2"
gaze_sub_id <- gaze_sub_id %>%
  dplyr::mutate(
    condition1 = ifelse(condition1 == "unrelated2", "unrelated", condition1)
  )
```

**What this code does**

* Replaces `unrelated2` with `unrelated`
* Ensures only **one column/category** for unrelated items
* Prepares the data for **proportional plotting or analysis**



**Summary**

* Aggregation is **optional** and depends on the type of analysis you plan to perform.
* Using `aggvars = "none"` is recommended when you want to **retain time-binned binary gaze data** for flexible downstream analyses.
* Combining duplicate conditions (like `unrelated2`) helps simplify visualization and interpretation.




---






### Visualizing Time Course Data

To simplify plotting time-course gaze data, we provide the `plot_IA_proportions()` function. This function allows you to plot looks to different areas of interest (AOIs) over time, with several customizable arguments:

- `ia_column`: column containing AOI labels (e.g., `target`, `cohort`, `unrelated`).  
- `time_column`: column containing time bins (e.g., `time_bin`).  
- `proportion_column`: column containing fixation or look proportions (e.g., `Fix`).  
- `condition_column`: optional, for grouping by experimental conditions.  
- `ia_mapping`: allows custom names for each AOI.  
- `use_color`: defaults to a **color-blind-friendly palette** from the `ggokabeito` package. Set to `FALSE` to generate a grayscale version using line types and shapes.  

> **Note:** `plot_IA_proportions()` works best after **downsampling your gaze data** with `downsample_gaze()`.



The code below shows how to generate **time-course plots for each condition**. The output uses facets for the three experimental conditions:

```r

# Smooth only plot
tcru_smooth <- ggplot(gaze_sub_L2_avg, aes(x = time_bin, y = Fix, color = condition1)) +
  geom_smooth(
    method = "loess",
    span = 0.2,
    se = FALSE,
    size = 1.2
  ) +
  facet_wrap(
    ~condition,
    labeller = labeller(
      condition = c(
        "TCUU-ENGSP" = "A) No Competitor",
        "TCUU-SPENG" = "B) Spanish-English",
        "TCUU-SPSP" = "C) Spanish-Spanish"
      )
    ),
    ncol = 3
  ) +
  theme_minimal() +
  theme(
    strip.text = element_text(size = 14),
    panel.spacing = unit(1, "lines")
  ) +
  labs(
    x = "Time since word onset (ms)",           # same as original x-axis
    y = "Proportion of Looks", # same as original y-axis
    color = "Interest Areas"              # same legend title as before
  )

# Print the figure
tcru_smooth

```

**Highlights:**

* The plot shows **proportion of looks** to each AOI over time.
* Facets allow comparison across experimental conditions.
* The plot is **fully customizable**, since `tcru` is a standard ggplot object.
* The saved figure can be used in manuscripts or presentations.




---








### Using Gorilla-Provided Coordinates

Up to this point, we have used a simple **quadrant approach** for defining AOIs. However, Gorilla provides **standardized coordinates** for each image on the screen, which reflect the actual location and size of the images in the experiment. To the authors’ knowledge, these coordinates have not been used in prior studies reporting webcam eye-tracking results.  

The goal of this section is to examine how gaze analyses look when we use the **Gorilla-provided AOI coordinates** instead of our custom quadrant definitions.



**Step 1: Get the eye-tracking files**

We first list all participant files and exclude calibration trials:

```r
# List all raw eye-tracking files
vwp_files_L2 <- list.files(
  here::here("data", "L2", "raw"),
  pattern = "\\.xlsx$",
  full.names = TRUE
)

# Remove calibration trials
vwp_paths_filtered_L2 <- vwp_files_L2[!grepl("calibration", vwp_files_L2)]
````

**Note:** `vwp_paths_filtered_L2` contains only the trial-level eye-tracking files to be used for AOI extraction.

---

**Step 2: Extract Gorilla-provided AOI coordinates**

The `extract_aois()` function retrieves standardized coordinates for the zones of interest. We specify the quadrants we want (`TL`, `BR`, `TR`, `BL`):

```r
aois_L2 <- extract_aois(
  vwp_paths_filtered_L2,
  zone_names = c("TL", "BR", "TR", "BL")
)
```

**What this code does:**

* Reads the filtered eye-tracking files
* Extracts the normalized coordinates for the specified AOIs
* Outputs a dataframe suitable for use in `assign_aoi()`

---

**Step 3: Assign gaze samples to Gorilla-provided AOIs**

We use the extracted coordinates to assign each gaze sample:

```r
assign_L2_gor <- webgazeR::assign_aoi(
  dat_colnames_L2,
  X = "x",
  Y = "y",
  aoi_loc = aois_L2
)
```

Then recode the numeric AOI labels into readable screen locations:

```r
AOI_L2_gor <- assign_L2_gor %>%
  mutate(
    loc1 = case_when(
      AOI == 1 ~ "BL",
      AOI == 2 ~ "TL",
      AOI == 3 ~ "TR",
      AOI == 4 ~ "BR"
    )
  )
```

**Notes:**

* `assign_aoi()` maps each gaze point to the correct AOI using the Gorilla-provided coordinates.
* `loc1` converts numeric AOI labels into standard quadrant labels.
* The AOIs using Gorilla coordinates tend to be **smaller** than the quadrant approach, which can result in slightly **noisier data**.

---

**Step 4: Label looks to conditions**

We compare the gaze location with the condition locations (`targ_loc`, `cohort_loc`, `unrelated_loc`, `unrelated2_loc`) to create binary look variables:

```r
AOI_L2_gor$target <- ifelse(AOI_L2_gor$loc1 == AOI_L2_gor$targ_loc, 1, 0)
AOI_L2_gor$unrelated <- ifelse(AOI_L2_gor$loc1 == AOI_L2_gor$unrelated_loc, 1, 0)
AOI_L2_gor$unrelated2 <- ifelse(AOI_L2_gor$loc1 == AOI_L2_gor$unrelated2_loc, 1, 0)
AOI_L2_gor$cohort <- ifelse(AOI_L2_gor$loc1 == AOI_L2_gor$cohort_loc, 1, 0)
```

---

**Step 5: Convert to long format**

```r
dat_long_aoi_me_L2_gor <- AOI_L2_gor %>%
  select(subject, trial, condition, target, cohort, unrelated, unrelated2, time, x, y, RT_audio) %>%
  pivot_longer(
    cols = c(target, unrelated, unrelated2, cohort),
    names_to = "condition1",
    values_to = "Looks"
  )
```

**What this does:**

* Reshapes the dataset so that each row represents a single gaze observation for one condition
* Prepares data for time-course plotting and analysis

---

**Step 6: Clean condition codes and align time**

```r
dat_long_aoi_me_comp_L2_gor <- dat_long_aoi_me_L2_gor %>%
  mutate(condition = str_replace(condition, "TCUU-SPENG\\d*", "TCUU-SPENG")) %>%
  mutate(condition = str_replace(condition, "TCUU-SPSP\\d*", "TCUU-SPSP")) %>%
  na.omit()

gaze_sub_L2_long_gor <- dat_long_aoi_me_comp_L2_gor %>%
  group_by(subject, trial, condition) %>%
  mutate(time = (time - RT_audio) - 300) %>%
  filter(time >= -200, time < 2000) %>%
  filter(x > 0, x < 1, y > 0, y < 1)
```

**Explanation:**

* Adjusts gaze time to align with actual audio onset
* Removes gaze points outside the screen bounds
* Sets the interest window from **-200 ms to 2000 ms**

---

**Step 7: Downsample and combine unrelated conditions**

```r
gaze_sub_L2_gor <- downsample_gaze(
  gaze_sub_L2_long_gor,
  bin.length = 100,
  timevar = "time",
  aggvars = c("condition", "condition1", "time_bin")
)

gaze_sub_L2_gor <- gaze_sub_L2_gor %>%
  group_by(condition, time_bin) %>%
  summarise(
    Fix = mean(Fix[condition1 %in% c("unrelated", "unrelated2")], na.rm = TRUE),
    condition1 = "unrelated",
    .groups = "drop"
  ) %>%
  bind_rows(
    gaze_sub_L2_gor %>% filter(!condition1 %in% c("unrelated", "unrelated2"))
  )
```

**Notes:**

* Downsamples the Gorilla-based AOI gaze data into 100 ms bins
* Averages the two unrelated conditions for plotting

---

**Step 8: Plot gaze time course using Gorilla coordinates**

```r
tcru <- plot_IA_proportions(
  gaze_sub_L2_gor,
  ia_column = "condition1",
  time_column = "time_bin",
  proportion_column = "Fix",
  condition_column = "condition",
  ia_mapping = list(
    target = "Target",
    cohort = "Cohort",
    unrelated = "Unrelated"
  )
) +
  facet_wrap(
    ~condition,
    labeller = labeller(
      condition = c(
        "TCUU-ENGSP" = "A) No Competitor",
        "TCUU-SPENG" = "B) Spanish-English",
        "TCUU-SPSP" = "C) Spanish-Spanish"
      )
    ),
    ncol = 1
  ) +
  theme(
    strip.text = element_text(size = 14),
    panel.spacing = unit(1, "lines")
  )

tcru

ggsave(
  here::here("_manuscript", "Figures", "Figure8.png"),
  width = 8,
  height = 12,
  dpi = 400
)
```

**Key Points:**

* The AOIs using Gorilla coordinates are **smaller than the quadrant approach**, producing slightly noisier but reasonable curves.
* This workflow demonstrates how to **use standardized AOIs provided by Gorilla** instead of manually defining quadrants.

> Using Gorilla-provided coordinates can validate the robustness of your AOI analyses and provide a direct comparison to the quadrant approach .




---









### Cluster Permutation Analysis (CPA)

After preprocessing, the next step is **statistical analysis**. For visual world paradigm (VWP) data, researchers are often interested in two questions:

1. Are there **overall differences in fixations** between conditions?
2. Are there **time-course differences** in fixations between conditions or participant groups?

One method suitable for answering these questions in a **time-resolved dataset** is **Cluster Permutation Analysis (CPA)**. CPA controls for multiple comparisons and autocorrelation, which is critical when analyzing time-series gaze data with many adjacent time points  .


#### CPA rationale

- CPA is **data-driven** and identifies clusters of consecutive time points where a condition difference is significant.  
- Originally popular in EEG and MEG analyses, CPA has been adapted for VWP studies and webcam eye-tracking  .  
- It increases **statistical power** while controlling **Type I error** across multiple comparisons.  

The CPA procedure involves three main steps:

1. **Cluster formation:**  
   - A statistical test (e.g., multilevel logistic regression) is applied to each time point.  
   - Adjacent time points exceeding a significance threshold (e.g., p < 0.05) are combined into clusters.  
   - A cluster-level statistic, typically the sum of t-values (`SumStatistic`), is computed for each cluster.  

2. **Null distribution creation:**  
   - Conditions are **randomly permuted within subjects** to generate a null distribution.  
   - The same cluster-level statistic is computed for each permutation.  
   - This accounts for temporal autocorrelation and multiple comparisons.  

3. **Significance testing:**  
   - The observed cluster statistics are compared to the null distribution.  
   - Clusters in the extreme 2.5% of the null distribution are considered significant (p < 0.05).



#### R workflow for CPA
**Spanish-Spanish condition**

**Step 1: Prepare the time-aligned gaze data**


```r
library(dplyr)

# Filter the Spanish-Spanish condition and focus on cohort vs. unrelated items
gaze_sub_L2_cp1 <- gaze_sub_id %>%
  filter(
    condition == "TCUU-SPSP",
    condition1 %in% c("cohort", "unrelated")
  ) %>%
  mutate(condition1_code = ifelse(condition1 == "cohort", 0.5, -0.5))
```

**Notes:**

* `condition1_code` is used as a contrast variable for CPA (`cohort = 0.5`, `unrelated = -0.5`).
* This prepares the dataset for a **binary logistic model** at each time bin.



#### Step 2: Aggregate to create the proportion of looks per bin

```r
# Aggregate gaze samples to compute proportion of looks (Fix) per time bin
gaze_sub_L2_avg <- gaze_sub_L2_cp1 %>%
  group_by(condition, time_bin, condition1) %>%
  summarise(
    Fix = mean(Looks, na.rm = TRUE),
    .groups = "drop"
  )
```

**Notes:**

* CPA and plotting require a **proportion column** (`Fix`).
* `time_bin` is the interval used for downsampling (e.g., 100 ms).
* This step converts the 0/1 binary gaze samples into **proportion of looks per bin**, smoothing variability.


#### Step 3: Run CPA using `cluster.glmer()`

```r
library(permutes)
library(permuco)

# Number of permutations
total_perms <- 10000

# Run multilevel logistic cluster permutation
cpa.lme <- cluster.glmer(
  Looks ~ condition1_code + (1 + condition1_code | subject),
  data = gaze_sub_L2_cp1,
  series.var = ~time_bin,
  nperm = total_perms
)
```

**Notes:**

* `cluster.glmer()` performs **multilevel logistic regression** at each time bin.
* `series.var = ~time_bin` specifies the temporal series for clustering.
* `nperm` is the number of permutations used to generate the null distribution.


#### Step 4: Extract significant clusters

```r
# Convert time_bin to numeric if needed
cpa.lme <- cpa.lme %>% mutate(time_bin = as.numeric(as.character(time_bin)))

sig.clusters <- cpa.lme %>%
  filter(Factor == "condition1_code", !is.na(cluster_mass), p.cluster_mass < 0.05) %>%
  group_by(cluster) %>%
  summarise(
    cluster_mass = max(cluster_mass),
    p.cluster_mass = max(p.cluster_mass),
    bin_start = min(time_bin),
    bin_end = max(time_bin),
    t = mean(t)
  ) %>%
  mutate(
    sign = ifelse(t < 0, -1, 1),
    time_start = (bin_start - 2) * 100,  # convert to milliseconds
    time_end = (bin_end - 2) * 100
  )
```

**Notes:**

* Conversion of `time_bin` from factor to numeric avoids errors with `min()`/`max()`.
* `time_start` and `time_end` give the **time window of significant clusters**.


#### Step 5: Plot time course with significant clusters

```r
library(ggplot2)

# Plot proportion of looks with shaded significant cluster
SPSP <- ggplot(gaze_sub_L2_avg %>% filter(condition == "TCUU-SPSP"),
               aes(x = time_bin, y = Fix, color = condition1)) +
  geom_smooth(method = "loess", span = 0.2, se = FALSE, size = 1.2) +
  geom_rect(aes(xmin = 500, xmax = 1100, ymin = -Inf, ymax = Inf),
            fill = "grey", alpha = 0.01) +
  theme_minimal() +
  labs(x = "Time (ms)", y = "Proportion of Looks", color = "AOI") +
  facet_wrap(~condition, ncol = 1) +
  theme(strip.text = element_text(size = 14),
        panel.spacing = unit(1, "lines"))

print(SPSP)
```

**Notes:**

* `geom_smooth()` creates a **smooth curve** for proportion of looks.
* `geom_rect()` highlights the significant CPA cluster (500–1100 ms in this example).
* Using `gaze_sub_L2_avg` ensures the `Fix` column exists and avoids the “column not found” error.


**Notes to readers:**

* CPA is **particularly useful for time-series VWP data** because it controls Type I error while accounting for temporal autocorrelation.
* The `cluster.glmer()` function allows multilevel modeling for repeated measures across participants.
* Downsampling and coding contrasts (`condition1_code`) are essential to reduce noise and define meaningful comparisons.
* The output (`sig.clusters`) provides **start and end times** of significant clusters and the **cluster mass statistic** for interpretation.

> In the Spanish-Spanish condition, one significant cluster was observed between 500 and 1,100 ms, indicating stronger competition effects for cohort items relative to unrelated items  .




---






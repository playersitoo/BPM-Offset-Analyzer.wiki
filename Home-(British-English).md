# BPM & Offset Analyzer — User Manual

Welcome to the official documentation of **BPM & Offset Analyzer**, a modular audio analysis tool designed specifically to optimise the workflow of osu! mappers.

---

## Table of Contents

1. **[Introduction and Features](#introduction-and-features)**
2. **[Installation and First Use Guide](#installation-and-first-use-guide)**
3. **[How the Analysis Works](#how-the-analysis-works)**
4. **[Step-by-Step Manual](#step-by-step-manual)**
5. **[Frequently Asked Questions and Support](#frequently-asked-questions-and-support)**

---

## 1. Introduction and Features
This application automates the detection of BPM changes and offsets directly from audio files, allowing creators to save time on rhythmic synchronisation.

* **Intuitive Interface:** Designed under a minimalist dark theme.
* **Local Processing:** All analysis is carried out locally on your PC using optimised Python scripts.
* **Compatibility:** Designed to seamlessly integrate with osu! mapping requirements.

---

## 2. Installation and First Use Guide
1. Head over to the **Releases** section of the repository and download the `.zip` archive corresponding to the Alpha version.
2. Extract the archive to any preferred location.
3. Open the resulting folder and look for the executable file (`main.exe`) inside the `main/` folder.
4. Check the `README.txt` file included in the package root if you require quick references in different languages.

---

## 3. How the Analysis Works
The application engine examines audio transients and spectral density to estimate the main beats and tempo variations, generating a detailed list of offsets and beats per minute (BPM).

---

## 4. Step-by-Step Manual
1. **Launch the application** by running the main file.
2. **Load the audio file** of the track you wish to analyse.
3. **Run the analysis** and wait for the system to process the metrics.
4. **Review the results list** generated on screen with the BPM changes and their exact timestamps.

---

## 5. Frequently Asked Questions and Support
* **What should I do if the analysis differs slightly from the rhythm?** *(Manual adjustment section coming soon)*.
* **Where to report bugs?** You can open an *Issue* directly in the project's GitHub repository.
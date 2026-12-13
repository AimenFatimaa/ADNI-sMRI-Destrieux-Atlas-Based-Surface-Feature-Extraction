# ADNI sMRI Destrieux Atlas-Based ROI Feature Extraction

## Overview

This repository contains the implementation of surface feature extraction pipeline for T1-weighted structural Magnetic Resonance Imaging (sMRI) data from the Alzheimer's Disease Neuroimaging Initiative (ADNI).

The pipeline uses the Destrieux 2009 cortical parcellation atlas (a2009s) to define anatomical regions and applies the `NiftiLabelsMasker` from Nilearn to extract regional mean-intensity features from preprocessed MRI volumes.

The purpose of this stage is to represent structural MRI data through measurements that can be used in subsequent statistical analysis and machine learning experiments for Alzheimer's disease research.

## Research Objective

The objective of this implementation is to extract region-level intensity features from preprocessed structural MRI scans using an anatomical atlas.

Rather than representing each MRI scan only as a three-dimensional image, this approach produces a structured feature representation in which measurements are associated with atlas-defined regions.

These regional features can subsequently be incorporated into feature analysis and classification workflows.

## Dataset

The MRI data used in this implementation were obtained from the Alzheimer's Disease Neuroimaging Initiative (ADNI).

- **Modality:** T1-weighted structural MRI (sMRI)
- **Diagnostic group processed:** Alzheimer's Disease (AD)
- **Number of MRI scans:** 397
- **Input:** Preprocessed NIfTI volumes

This notebook demonstrates the extraction process using the AD group. The implementation can be adapted to other diagnostic groups by changing the input directory.

## Methodology

### 1. Input MRI Data

Preprocessed T1-weighted MRI volumes are provided in NIfTI format. Each volume is loaded using NiBabel before regional feature extraction.

### 2. Anatomical Parcellation

The Destrieux 2009 atlas is retrieved using Nilearn's atlas-fetching functionality.

The atlas provides anatomical labels that define cortical regions. These labels are used to establish the regional framework for feature extraction.

### 3. Regional Feature Extraction

The `NiftiLabelsMasker` is applied to the MRI volumes using the Destrieux atlas.

The masker calculates regional mean-intensity measurements for the atlas-defined regions. Feature standardization is disabled (`standardize=False`) in the current implementation.

### 4. Feature Matrix Construction

The extracted regional measurements are organized into a tabular feature matrix.

Each row represents an MRI scan, while the columns contain the extracted regional measurements and a subject identifier.

## Implementation and Experimental Output

The current execution produced the following results:

| Description                           |    Result |
| ------------------------------------- | --------: |
| AD MRI scans processed                |       397 |
| Atlas labels reported by the notebook |       151 |
| Extracted feature values per scan     |       148 |
| Output matrix dimensions              | 397 × 149 |
| Missing values in output              |         0 |

The output contains 397 subject records, one subject identifier column, and 148 extracted feature columns.

**Important implementation note:** The current execution reports 151 atlas labels but only 148 extracted feature values. The output also contains a Background column. The current label-filtering and label-alignment logic therefore requires verification before the feature columns can be treated as correctly mapped anatomical ROI measurements. The reported feature count should not be interpreted as confirmation that all 148 columns have been correctly matched to anatomical regions.

## Requirements

The implementation uses the following Python libraries:

- Nilearn
- NiBabel
- NumPy
- Pandas

The notebook was originally executed in a Kaggle environment (NVIDIATeslaP100,16GBVRAM) +PyTorch. Input and output directory paths should be updated when running it in another environment.

## Data Availability

The original ADNI MRI scans are not included in this repository. Access to ADNI data is subject to the applicable ADNI data-use and access requirements.

A small sample of the extracted feature output may be provided for demonstration and inspection purposes. No participant-level MRI scans or original imaging files are distributed through this repository.

## Disclaimer

This repository documents an experimental feature extraction implementation for structural MRI research. The extracted regional measurements are intended for research and subsequent analytical workflows, not for clinical diagnosis.

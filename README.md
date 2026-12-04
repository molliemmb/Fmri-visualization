# Visualization of fMRI data associated with autism

Author: [Mollie Bergman]

Date: 4/12 - 2026

Data source: [Neurosynth - Autism](https://neurosynth.org/analyses/terms/autism/)

## Project description

This project visualizes fMRI data associated with autism using Python.
The data were downloaded from Neurosynth and are visualized on an anatomical brain image.
A histogram is also created to show the distribution of positive voxel values.

## Table of contents

- fmri_visualization.ipynb: Notebook containing the code and figures.
- anatomical.nii: Structural MRI data.
- autism_uniformity-test_z_FDR_0.01.nii: Functional data from Neurosynth.
- README.md: Description of the project.

## Python packages

- os
- glob
- nibabel
- nilearn
- matplotlib

## Installation

Python version: 3.12.4

Create a conda environment:

    conda create --name fmri_project python=3.12.4

Activate the environment:

    conda activate fmri_project

Install the required packages:

    pip install nibabel nilearn matplotlib ipykernel

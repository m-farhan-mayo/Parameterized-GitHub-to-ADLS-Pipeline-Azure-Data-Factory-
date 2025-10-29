# Parameterized-GitHub-to-ADLS-Pipeline-Azure-Data-Factory

This repository contains the Azure Data Factory (ADF) JSON definitions for a data ingestion pipeline. The pipeline is designed to extract data (like CSVs or JSONs) directly from a GitHub repository (using its raw file URL) and load it into a "Raw" layer in Azure Data Lake Storage (ADLS).

The project showcases two different implementations to demonstrate the power of parameterization:

A Standard (Hard-Coded) Pipeline: A basic, one-time pipeline for a specific file.

A Dynamic (Parameterized) Pipeline: A flexible, reusable pipeline that can load any file from GitHub to any location in ADLS just by passing it parameters.

Key Concepts & Project Recall (File Breakdown)
This is what each folder represents, helping you recall the project's logic:

Git To Raw_support_live (The Standard Pipeline)

Purpose: This is the simple, hard-coded version.

dataset/DS_HTTP.json: This is the Source Dataset. It's configured to point to a single, specific file URL in GitHub.

dataset/DS_RAW.json: This is the Sink Dataset. It's configured to point to a single, specific folder and filename in your Data Lake.

pipeline/Git To Raw.json: This pipeline contains a Copy Data activity that connects DS_HTTP to DS_RAW. It only does one job and is not reusable.

Git To Raw Dynamic_support_live (The Advanced/Dynamic Pipeline)

Purpose: This is the flexible, powerful, and reusable version. This is the main point of the project.

dataset/GitDynamic.json (Dynamic Source): This HTTP dataset doesn't have a hard-coded URL. Instead, its URL is set by a parameter (e.g., @dataset().source_url).

dataset/SinkDynamic.json (Dynamic Sink): This Data Lake dataset doesn't have a hard-coded folder or file path. Its path is set by parameters (e.g., @dataset().sink_folder, @dataset().sink_file).

pipeline/Git To Raw Dynamic.json: This is the "smart" pipeline.

It defines its own parameters (like p_source_url, p_sink_folder, p_sink_file).

When you run this pipeline, you provide values for these parameters.

The pipeline then passes these values down to the dynamic datasets, telling the Copy Data activity exactly which file to get from GitHub and where to put it in the Data Lake.

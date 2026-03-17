# Job Displacement Tracker

See which jobs AI will eliminate first.

## What it does

Analyzes 18,000+ job tasks from O*NET to calculate AI exposure scores for every role. Interactive Tableau dashboard shows exactly which positions are vulnerable to automation and which are surprisingly safe. Built on Databricks using PySpark and Medallion architecture for enterprise-scale workforce planning.

## Why

Most AI impact predictions are guesswork. This uses actual task-level data to show real exposure patterns across industries and roles.

## How it works

• Ingests O*NET occupational task database (18k+ tasks across all job categories)
• Regex-based feature engineering identifies automation-susceptible language patterns
• PySpark pipeline processes data through Bronze → Silver → Gold medallion layers
• Gold-layer Delta tables are exported to CSV for Tableau Public
• Tableau Public dashboard visualizes exposure scores and trends by role, industry, and skill level

## Get started

Clone the repo and follow the Databricks notebook flow (Bronze → Silver → Gold).
Export Gold tables to CSV and upload them to Tableau Public (no direct connector in Tableau Public).

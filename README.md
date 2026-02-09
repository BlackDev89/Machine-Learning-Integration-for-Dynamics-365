**Custom Machine Learning Integration for Dynamics 365 Demand Planning**

**Overview**

This repository demonstrates how to integrate custom Azure Machine Learning models with Microsoft Dynamics 365 Demand Planning. It serves as a reference implementation showing how Demand Planning can consume externally trained machine learning models for forecasting scenarios.

The implementation focuses on reading structured input data from Demand Planning, handling both standard and custom parameters, producing outputs compatible with Dynamics 365 forecasting pipelines, and deploying and executing models using Azure Machine Learning Batch Endpoints.

This repository is intended for learning, prototyping, and architectural reference purposes only and is not designed for direct production deployment.

**Intended Audience**

This project is intended for Dynamics 365 Supply Chain consultants, Azure solution architects, data scientists working with enterprise ERP systems, developers implementing custom machine learning forecasting for Demand Planning, and professionals with extensive experience in Dynamics 365 and Azure platforms.

**Repository Contents**

The repository includes architecture and integration documentation, an Azure ML–compatible scoring script for inference, a Dockerfile for building a custom runtime environment, and demo videos that walk through end-to-end setup and execution.

**Usage Guidance**

This repository should be treated as a reference architecture, a starting point for customization, and a proof-of-concept implementation.

Before using this approach in production, additional considerations must be addressed, including scalability and performance tuning, secure secret management using Azure Key Vault, logging and monitoring, retry and error-handling mechanisms, cost optimization and governance, and robust data validation.

**End-to-End Implementation Guide**

**Azure Machine Learning Setup**

Create a compute cluster in Azure ML Studio by selecting an appropriate virtual machine size based on workload requirements.

Create a custom environment using a Docker-based configuration. Upload the Dockerfile and environment configuration as a packaged archive.

Prepare the scoring script using the provided template and ensure it is compatible with Azure ML batch inference execution.

Register the model within Azure Machine Learning by uploading the scoring script and associated assets.

Create a batch endpoint by selecting the registered model, custom environment, and compute cluster.

Add a deployment to the batch endpoint and configure it as the default deployment.

**Azure App Registration**

In the Azure Portal, register a third-party application. Assign the application access to the Azure Machine Learning workspace and the associated storage account. Generate a client secret and securely store the secret value.

**Demand Planning Connection Configuration**

Configure Dynamics 365 Demand Planning with the Azure subscription ID, resource group, workspace name, storage account name, application ID, and application secret obtained from the Azure app registration.

**Using Custom Machine Learning in Forecasting**

Within Dynamics 365 Demand Planning, navigate to forecast profiles and add a custom forecasting step. Configure the custom action to use the Azure Machine Learning batch endpoint. Once configured, the custom ML model becomes part of the Demand Planning forecast pipeline.

**Architecture Highlights**

The solution leverages Azure Machine Learning batch endpoints for scalable inference, Docker-based environments for reproducibility, seamless ERP-to-machine-learning integration, enterprise-grade extensibility, and alignment with Microsoft-recommended architectural practices.


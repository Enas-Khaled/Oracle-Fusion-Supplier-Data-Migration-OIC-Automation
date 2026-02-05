# Oracle-Fusion-Supplier-Data-Migration-OIC-Automation
This repository showcases a complete end-to-end data migration solution for Oracle ERP Cloud. The project transitions from a manual FBDI (File-Based Data Import) process to a fully automated, event-driven integration using Oracle Integration Cloud (OIC).

##Project Overview
The goal of this project was to automate the bulk onboarding of suppliers. I moved from a manual process—prone to human error—to an automated pipeline that fetches files from an SFTP server and monitors import status via asynchronous callbacks.

####Part 1: Manual FBDI & Functional Process
Objective: Establish a functional baseline for Supplier imports.

Key Tasks: * Data mapping using the SupplierImportTemplate.xlsm.

Generating CSV/ZIP files via internal macros.

Manual execution of the Load Interface File for Import and Import Suppliers ESS jobs.

Outcome: Validated data structures and mapping logic before automation.

####Part 2: OIC Automated Migration & Callback
Objective: Orchestrate the end-to-end migration via OIC.

Technical Flow:

Extract: OIC fetches the Supplier CSV file from a secure SFTP Server.

Transform: Data mapping within OIC using the Oracle ERP Cloud Adapter.

Load: Invocation of the uploadFileToUcm and submitESSJobRequest operations.

Monitor (Callback): Created a separate integration subscribing to the ERP Business Event (ErpIntegrationOutboundEvent).

Outcome: Real-time visibility into the success or failure of bulk imports without manual polling.

## Technical Stack
Integration Platform: Oracle Integration Cloud (OIC) Gen 2/3

ERP Application: Oracle Fusion Cloud (ERP / SCM)

Adapters Used: ERP Cloud Adapter, FTP Adapter

Messaging: XML/XSD, SOAP/REST, CSV

Methodology: FBDI (File-Based Data Import), Asynchronous Callback Pattern


## Demos
Watch Part 1 Demo [https://youtu.be/NItUOXz-DBc] - Manual Process Walkthrough

Watch Part 2 Demo [https://youtu.be/RT7T9BSW3vU] - OIC Build & Callback Execution

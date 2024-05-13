Welcome to the haemosphere-introduction wiki!

Table of Contents
1. [Overview](#1.-Overview)
2. [Onboarding Page](#2.-Onboarding-Page)
3. [Intakes' Progress](#3.-Intakes'-Progress)

# 1. Overview
Haemosphere.org is a publicly available database of blood cell gene expression. The haematopoietic research community is a diverse group which contains researchers with various levels of experience in analysing expression data, so we have created this resource to allow easy and fast access to the data for all researchers, and to provide access to the raw data for those who wish to follow up with their own analyses. The main function is that it helps researchers understand which genes are turned on in different blood cell types, by allowing to them to search for their favourite genes, view plots comparing cell types and download data and plots of interest.

We would like to improve the use of this site for the research community by improving the user experience and making sure that it is robust and easy to maintain so that it will be available for the community long term.

The current production haemosphere project is using Python 2, and is running on the Melbourne Research Cloud. We want to migrate the current project into using Python 3. 

# 2. [Onboarding Page](Onboarding-page)


# 3. Intakes' Progress

| Intake | Presentations | Key Takeaways | Documentations | Potential Improvements |
|:--------|:--------|:---------------|:---------------|:---------------|
|2024 SM1| [Video](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/stream.aspx?id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FHaemosphere%20Introduction%2FFinal%20Presentation%20%2D%20Haemosphere%20%2D%20Semester%201%202024%2Emp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E690f252e%2Dd745%2D4559%2D8b96%2Dc66410140934) <br> [Slides](https://wehieduau.sharepoint.com/:p:/r/sites/StudentInternGroupatWEHI/_layouts/15/Doc2.aspx?action=edit&sourcedoc=%7B0516d317-8f25-4688-8c8b-39a9b8b52d13%7D&wdOrigin=TEAMS-MAGLEV.teamsSdk_ns.rwc&wdExp=TEAMS-TREATMENT&wdhostclicktime=1715585021308&web=1) | 1. Modify the code to support the system in Python 3 <br> 2. Develop test cases and conduct regression testing​ <br> 3. Develop shell scripts for easier system installation on new servers <br> 4. Transfer all the program source code to Github and ensure the migration is safe and secure |  [Technical Notes](https://wehieduau.sharepoint.com/:f:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Haemosphere%20Introduction/Technical%20Notes%20Semester%201%202024?csf=1&web=1&e=7h4r4R) | 1. Concurrent Issue: multi-user problem​ <br> 2. Data Loading Problem: py3 speed – loading time​; Introducing Pickle instead of h5​ <br> 3. Data-public user.sqlite credentials: delete / encryption for data users​ |

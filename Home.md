
<img src="https://github.com/IMI-ConcePTION/ConceptionTools/blob/master/CONCEPTION-logo-with-text.png" width="200"  alt="Logo of ConcePTION">


# ConceptionTools

## Contents
  - [Introduction](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#introduction)
  - [The ConcePTION pipeline](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#the-conception-pipeline)
  - [ConcePTION Common Data Model documentation](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#conception-common-data-model-documentation)
  - [ConcePTION Catalogue of data sources](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#conception-catalogue-of-data-sources)
  - [Tools to support Extract, Transform and Load of data sources to the ConcePTION CDM](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#tools-to-support-extract-transform-and-load-of-data-sources-to-the-conception-cdm)
  - [INSIGHT-Quality checks](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#quality-checks)
  - [ConcePTION Pregnancy Algorithm](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#conception-pregnancy-algorithm)
  - [Open source functions to build and document study scripts](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#open-source-functions-to-build-and-document-study-scripts)
  - [Repositories of studies using the ConcePTION pipeline](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#repositories-of-studies-using-the-conception-pipeline)
  - [Published studies based on the ConcePTION pipeline](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#published-studies-based-on-the-conception-pipeline)
- [Publicly available reports based on the ConcePTION pipeline for EMA funded projects](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#publicly-available-reports-based-on-the-conception-pipeline)  

## Introduction

The [IMI-ConcePTION Project](https://www.imi-conception.eu/) has created a pipeline to conduct pharmacoepidemiology studies based on real-world data sources. To this date, the pipeline has been used in [multiple studies](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#published-studies-based-on-the-conception-pipeline) conducted by several European networks. The pipeline can be used to study use and safety of medicines in pregnancy and lactation, or for a vast range of different research questions.

This wiki documents the resources available online to adopt and apply the ConcePTION pipeline.

[Back to the Table of Contents of this Wiki](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#conceptiontools)

## The ConcePTION pipeline

The ConcePTION pipeline represents the pathway of data transformations from original data to the figure and tables displaying results of a study as a sequence of 5 steps. The pipeline was first introduced in [Deliverable 7.5](https://zenodo.org/records/5829417#.YfraCerMK3A) based on a previous paper by [Gini and colleagues](https://pubmed.ncbi.nlm.nih.gov/27014709/), and further detailed in [Deliverable 7.11](https://zenodo.org/records/5829464#.YfraFurMK3A).

The pipeline foresees 6 types of data (D1, ..., D6) and 5 steps of transformations between them (T1, ..., T5). This is a graphical representation of the pipeline

<img src="https://github.com/IMI-ConcePTION/ConceptionTools/blob/master/ConcePTION_pipeline.jpg" width="1000"  alt="Graphical representation of the ConcePTION pipeline">

The steps are as follows

- D1 - Original data: this is the original data source, collected for purposes non necessarily including research
- T1 - Extract Transform and Load (ETL): this is the process of extracting from D1 an instance and converting it to a Common Data Model; in the IMI-ConcePTION project we use the ConcePTION CDM
- D2 - Common Data Model: this is the result of the conversion
- T2 - Create study variables: when a study protocol is specified, variables are derived from the CDM
- D3 - Study variables: datasets containing the study subjects (pregnancies, persons, ...) and their study variables, as needed to enact the study protocol.
- T3 - Apply study design: select, censor, match, ... as requested by the study protocol to create the analytic dataset
- D4 - Analytic dataset: dataset ready to enter descriptive or statistical analysis
- T4 - Data analysis: descriptive or statistical analysis
- D5 - Results: dataset storing the results of the data analysis
- T5 - Visualization: creation of figures and tables
- D6 - Figures and tables 

In the pipeline, all the data D1, D2, D3 and D4 are stored at the premises of the Data Access Partners (DAPs). T1 is programmed by the programmers of the DAP, while T2, T3 and T4 are included in a common program, The data D5 are shared in a secure environment. 

[Back to the Table of Contents of this Wiki](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#conceptiontools)



## ConcePTION Common Data Model documentation

The ConcePTION Common Data Model (CDM) was introduced in [Deliverable 7.5](https://zenodo.org/records/5829417#.YfraCerMK3A) and published in the paper by Thurin and colleagues, available at [this link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9299060/). It is the currently used D2 in the [ConcePTION pipeline](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#the-conception-pipeline), but the pipeline may also be applied to other CDM.

The ConcePTION CDM version 2.2. is documented as follows
  - data tables at [this link](https://docs.google.com/spreadsheets/d/1hc-TBOfEzRBthGP78ZWIa13C0RdhU7bK/edit#gid=1487494279)
  - vocabulary at [this link](https://docs.google.com/spreadsheets/d/1idAEKC440rkIYIxCSRmEVgEPj_UouUI-I3kxNCpJt3U/edit#gid=583543248)
  - suggestions to the vocabulary at [this link](https://docs.google.com/spreadsheets/d/1vPZwzQyjXlmmE1vvx3r1Jkw3Juz2DLjU9dKgEo8MijE/edit#gid=1097236952)

A simulated instance of the ConcePTION CDM is available [at this link](https://github.com/IMI-ConcePTION/DP3-MS-SLE/tree/main/i_simulated_data_instance).

[Back to the Table of Contents of this Wiki](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#conceptiontools)

## ConcePTION Catalogue of data sources

The ConcePTION Catalogue of data sources was described in [this deliverable](https://www.imi-conception.eu/results/deliverables/) and in the paper by Swertz and colleagues available at [this link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9719789/).

It can be accessed [at this link](https://conception-acc.molgeniscloud.org/conception/catalogue/#/) upon registration. Registration is currently restricted to members of the ConcePTION Consortium. 

It describes the original data sources (D1 in the [ConcePTION pipeline](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#the-conception-pipeline)) available to conduct studies.

[Back to the Table of Contents of this Wiki](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#conceptiontools)

## Tools to support Extract, Transform and Load of data sources to the ConcePTION CDM

The process to Extract, Transform and Load (ETL) a data source to the ConcePTION CDM (T1 in the [ConcePTION pipeline](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#the-conception-pipeline)) is [described with videos and slides that can be accessed in this folder](https://drive.google.com/drive/folders/18eo5X0SN88yUOD-edf-bmSt5e4JxRG28).

A template of the ETL Documentation Document is available [at this link](https://docs.google.com/document/d/1ITGlaw9dQV1axn8iIIEyqHVbDybx8s7S/edit
), and a completed example is [at this link](https://docs.google.com/document/d/1QXUkud6-O_jimjL_iMivQH056X-X0oJm/edit).

The requirements for a script executing the ETL design are described [at this link](https://docs.google.com/document/d/1qpOyEg3fLhhd_bTN9ITIocidO7Aopeba/edit).

[Back to the Table of Contents of this Wiki](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#conceptiontools)

## Data quality checks - INSIGHT tool

Two suites of level checks are available before starting any study on an instance of the ConcePTION CDM.

   - [INSIGHT Level 1](https://github.com/UMC-Utrecht-RWE/INSIGHT-Level1) to assess the integrity of the ETL process from an original instance of a data source to a ConcePTION CDM instance, to provide feedback on the integrity of the ETL, and to produce high-level characterization of the data
   - [INSIGHT Level 2](https://github.com/UMC-Utrecht-RWE/INSIGHT-Level2) to assess internal consistency both within and between tables of the ConcePTION CDM instance
   - [INSIGHT Level 3](https://github.com/UMC-Utrecht-RWE/INSIGHT-Level3) A third suite can be used to support feasibility of a study by producing high-level characterization data tailored to the research question

A paper by Hoxhaj et al. describing the level checks is pre-printed and can be found [in this link](https://www.medrxiv.org/content/10.1101/2023.10.30.23297753v1)

[Back to the Table of Contents of this Wiki](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#conceptiontools)

## ConcePTION Pregnancy Algorithm

An updated algorithm was designed based on the work of Matcho et al. available at [this link](https://pubmed.ncbi.nlm.nih.gov/29389968/) to create an algorithm to identify pregnancies in real world data sources that can be tailored to the specifics of each data source. The algorithm is available [in this repository](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/wiki). This work is reported in Deliverable 7.16 available [at this link](https://zenodo.org/records/13860418).

[Back to the Table of Contents of this Wiki](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#conceptiontools)

## Open source functions to build and document study scripts

Multiple open-source functions are available to support studies conducted with the [ConcePTION pipeline](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#the-conception-pipeline) 

- **packages to retrieve records from the data (step T2)**

   - [CreateConceptSetDatasets](https://github.com/ARS-toscana/CreateConceptSetDatasets): this function retrieves records based on lists of codes (concept sets). It inspects a set of input tables af data and creates a group of datasets, each corresponding to a concept set. Each dataset contains the records of the input tables that match the corresponding concept set and is named out of it.
   - [CreateItemsetDatasets](https://github.com/ARS-toscana/CreateItemsetDatasets): this function retrieves records based on list of strings (item sets). It inspects a set of input tables af data and creates a group of datasets, each corresponding to a item set. Each dataset contains the records of the input tables that match the corresponding item set and is named out of it.

- **packages to process records recordwise, or across records of the same subject (step T2)** 

   - [MergeFilterAndCollapse](https://github.com/ARS-toscana/MergeFilterAndCollapse): this function accesses a dataset containing one observation per unit of observation that is to be merged with one or more longitudinal datasets. The result is then filtered per some conditions (eg on the timeframe of the longitudinal observations), and then, as an option, collapsed to obtain again one record per unit of observation.
   - [CreateSpells](https://github.com/ARS-toscana/CreateSpells): this function takes as input a dataset with multiple time windows per unit of observation. Multiple categories of time windows may be recorded per unit, and time windows of the same unit may overlap, even within the same category. The purpose of the function is to create a dataset where the time windows of each person and category are disjoint (i.e., spells)

- **packages to inspect components of a same variable (step T2)** 

   - [ApplyComponentStrategy](https://github.com/ARS-toscana/ApplyComponentStrategy): this function takes as input a dataset where component algorithms have been assigned, and the instructions to build composite algorithms based on them. It produces a dataset where the composites have been calculated, and a dataset where the overlap of selected pairs of algorithms is computed

- **packages to produce analytic datasets (step T3)** 

   - [CreateFlowChart](https://github.com/IMI-ConcePTION/CreateFlowChart): this function applies exclusion criteria to a dataset of persons and produces the study population, as well as a dataset of counts of the impact of each exclusion criterion.
   - [CountPersonTime](https://github.com/IMI-ConcePTION/CountPersonTime): this function splits the person time of each person, discards person time that is outside of the study period, and labels the remaining period with calendar years (or months or days) according to (possibly time-dependent) categorical variables; moreover, it computes person time per each of the events of interest, by applying censoring after the first occurrence of the event, and indicates whether an event is observed; finally, it counts events; the output can be individual or aggregated.
   - [CountPrevalence](https://github.com/IMI-ConcePTION/CountPrevalence): this function is meant to be used in studies where point and/or period prevalence of one or more conditions, or prevalence of use of a medicinal product, need to be computed in multiple points or spans of times (years, or months, ...), possibly across strata of categorical variables such as age band and/or sex.
   - [GenerateMatchedDataset](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki): this function takes as input at least two datasets, main_input and candidate_matches, each listing units of observations just once. It generates pairwise combinations of the units of observations, matched on a number of criteria, which may or may not involve time. A limited number of pairs per each unit of observation of main_input may be specified, or the complete set of pairs may be generated, if requested and if memory allows.

- **packages to produce archives of results (step T4)** 

  - [Cube](https://github.com/ARS-toscana/Cube/wiki): this function takes as input a dataset with measures labelled with a combination of the minimum levels of a set of predefined dimensions. A _dimension_ is a set of variables in hierarchical order. The set of variables in a dimension are called its _levels_. The function applies summary statistics (sum, mean, ...) to specified numeric columns. Summary statistics are computed over all the permutations of all levels of the dimensions, thus generating partial statistics.

   
- **tools to support study script development and documentation** 
   - [CreateDAG](https://github.com/ARS-toscana/GenerateDAG): this is a set of functions (in the future a package) which aims to document the flow of a study script. It transforma a spreadsheet containing name of scripts and their input and output datasets (index of the script) to a DAG in XML format, understood by the software draw.io (now reachable to [diagrams.net](https://www.diagrams.net/)). After importing the diagram to draw.io, it can be modified in a GUI and exported as an image or HTML. Additional functionalities are under development, including the ability to link name of the scripts to the actual code in a GitHub repository, and to read codebooks of the input/output datasets to transform them in html pages, also linked to the the diagram. A prototype of this representation is available at [this link](https://ars-toscana.github.io/Documentation/DAG_ROC20_Readiness.html) for the [Covid Vaccine Monitoring](https://github.com/VAC4EU/CVM/wiki/Covid-Vaccine-Monitoring-final-scripts-repository) study.
   
The following packages are currently under development

   - [CreateDaysOfTreatment](https://github.com/IMI-ConcePTION/CreateDaysOfTreatment): this function takes as input a dataset containing longitudinal records of prescriptions or dispensings, alongside with other information (e.g., Defined Daily Dose (DDD)), and a ‘recipe’ of choice of the investigator. The output of CreateDOT is a new variable containing the number of days of treatment prescribed/dispensed, per individual prescription/dispensing record. 
   - [GenerateTDDataset](https://github.com/ARS-toscana/GenerateTDDataset/wiki): this function takes as input two datasets of time-dependent variables (TD datasets) and generates a third TD dataset where all the variables are listed with updated, non-overlapping periods of validity. If the periods of observations of the two datasets are different, the function provides options to assign the value of the TD variables during the unobserved periods.
  
   

[Back to the Table of Contents of this Wiki](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#conceptiontools)

## Repositories of studies using the ConcePTION Pipeline

- ConcePTION Demonstration Projects
  - [Demonstration Project 1](https://github.com/IMI-ConcePTION/DP1-Neuropathic-pain)
  - [Demonstration Project 2](https://github.com/IMI-ConcePTION/DP2_SSRI-SNRI)
  - [Demonstration Project 3](https://github.com/IMI-ConcePTION/DP3-MS-SLE)
  - [Demonstration Project 4]() (access currently restricted)
  - [Demonstration Project 5]() (access currently restricted)

- VAC4EU repositories
  - [Early Covid Vaccine Monitoring](https://ars-toscana.github.io/ECVM/en/)
  - [Covid Vaccine Monitoring](https://github.com/VAC4EU/CVM/wiki/Covid-Vaccine-Monitoring-final-scripts-repository)
  - [Covid Vaccines Effectiveness](https://github.com/VAC4EU/CoVE-Public)

- CONSIGN project
  - [COVID-19 infection and medicines in pregnancy](https://github.com/UMC-Utrecht-RWE/CONSIGN-public) 

- EU PE & PV Research Network
  - [Risk minimization measures for Valproates](https://github.com/LOT4/LOT4STUDIES) 
  - [Risk minimization measures for Retinoids](https://github.com/LOT4/LOT4STUDIES) 


[Back to the Table of Contents of this Wiki](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#conceptiontools)

## Published studies by Work Package 7 members

- Hollestelle MJ, van der Graaf R, Sturkenboom MC, van Delden JJ. An ethics framework for the transition to an operational learning healthcare system. Learn Health Syst. 2024 Mar 14;8(3):e10414. doi: 10.1002/lrh2.10414. PMID: 39036527; PMCID: PMC11257051.
- Hollestelle MJ, van der Graaf R, Sturkenboom MCJM, Cunnington M, van Delden JJM. Building a Sustainable Learning Health Care System for Pregnant and Lactating People: Interview Study Among Data Access Providers. JMIR Pediatr Parent. 2024 Feb 8;7:e47092. doi: 10.2196/47092. PMID: 38329780; PMCID: PMC10884907
- Hollestelle MJ, van der Graaf R, Sturkenboom MC, van Delden JJ. Stimulating solidarity to improve knowledge on medications used during pregnancy : A contribution from the ConcePTION project. BMC Med Ethics. 2023 Jun 27;24(1):44. doi: 10.1186/s12910-023-00924-x. PMID: 37370079; PMCID: PMC10304330.
- Thurin NH, Pajouheshnia R, Roberto G, Dodd C, Hyeraci G, Bartolini C, Paoletti O, Nordeng H, Wallach-Kildemoes H, Ehrenstein V, Dudukina E, MacDonald T, De Paoli G, Loane M, Damase-Michel C, Beau AB, Droz-Perroteau C, Lassalle R, Bergman J, Swart K, Schink T, Cavero-Carbonell C, Barrachina-Bonet L, Gomez-Lumbreras A, Giner-Soriano M, Aragón M, Neville AJ, Puccini A, Pierini A, Ientile V, Trifirò G, Rissmann A, Leinonen MK, Martikainen V, Jordan S, Thayer D, Scanlon I, Georgiou ME, Cunnington M, Swertz M, Sturkenboom M, Gini R. From Inception to ConcePTION: Genesis of a Network to Support Better Monitoring and Communication of Medication Safety During Pregnancy and Breastfeeding. Clin Pharmacol Ther. 2022 Jan;111(1):321-331. doi: 10.1002/cpt.2476. Epub 2021 Nov 26. PMID: 34826340; PMCID: PMC9299060.
- Hoxhaj V, Andaur Navarro CL, Riera-Arnau J, et al. INSIGHT: A Tool for Fit-for-Purpose Evaluation and Quality Assessment of Standardized Observational Data Sources for Real World Evidence on Medicine and Vaccine Safety. Pharmacoepidemiol Drug Saf. 2025;34(1):e70089. doi:10.1002/pds.70089
- Mølgaard-Nielsen D, Mitter V, Lupattelli A, et al. Identification of gestational diabetes mellitus in European electronic healthcare databases: insights from the ConcePTION projectBMJ Open 2025;15:e102343. doi: 10.1136/bmjopen-2025-102343
- Limoncella G, Girardi A, Bartolini C, et al. Identifying Pregnancies in Population-Based Data Sources: Development and Application of the ConcePTION Pregnancy Algorithm. Pharmacoepidemiol Drug Saf. 2026;35(8):e70438. doi:10.1002/pds.70438

## Published studies based on the ConcePTION pipeline

  - Hurley E, Geisler BP, Lupattelli A, Poblador-Plou B, Lassalle R, Jové J, et al. COVID-19 and pregnancy: A European study on pre- and post-infection medication use. Eur J Clin Pharmacol. 2024 Feb 12. doi: 10.1007/s00228-024-03639-z.
  - Abtahi S, Pajouheshnia R, Durán CE, Riera-Arnau J, Gamba M, Alsina E, et al. Impact of 2018 EU Risk Minimisation Measures and Revised Pregnancy Prevention Programme on Utilisation and Prescribing Trends of Medicinal Products Containing Valproate: An Interrupted Time Series Study. Drug Saf. 2023 Jun 9; https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10252161/
  - Bots SH, Riera-Arnau J, Belitser SV, Messina D, Aragón M, Alsina E, et al. Myocarditis and pericarditis associated with SARS-CoV-2 vaccines: A population-based descriptive cohort and a nested self-controlled risk interval study using electronic health care data from four European countries. Frontiers in Pharmacology. 2022;13. Available from: https://www.frontiersin.org/articles/10.3389/fphar.2022.1038043
  - Durán CE, Riera-Arnau J, Abtahi S, Pajouheshnia R, Hoxhaj V, Gamba M, et al. Impact of the 2018 revised Pregnancy Prevention Programme by the European Medicines Agency on the use of oral retinoids in females of childbearing age in Denmark, Italy, Netherlands, and Spain: an interrupted time series analysis. Front Pharmacol. 2023;14:1207976. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10469888/
  - Riefolo F, Castillo-Cano B, Martín-Pérez M, Messina D, Elbers R, Brink-Kwakkel D, et al. Effectiveness of homologous/heterologous booster COVID-19 vaccination schedules against severe illness in general population and clinical subgroups in three European countries. Vaccine. 2023 Oct 17; Available from: https://www.sciencedirect.com/science/article/pii/S0264410X23011817
  - Sturkenboom M, Messina D, Paoletti O, Burgos-Gonzalez A de, García-Poza P, Huerta C, et al. Cohort monitoring of 29 Adverse Events of Special Interest prior to and after COVID-19 vaccination in four large European electronic healthcare data sources. medRxiv; 2022. p. 2022.08.17.22278894. Available from: https://www.medrxiv.org/content/10.1101/2022.08.17.22278894v1
  - Willame C, Dodd C, Durán C, Elbers R, Gini R, Bartolini C, et al. Background rates of 41 Adverse Events of Special Interest for COVID-19 vaccines in 10 European healthcare databases - An ACCESS cohort study. Vaccine. 2022 Nov 22; Available from: https://www.sciencedirect.com/science/article/pii/S0264410X22014293. 
  - Beau AB, Paoletti O, Bénévent J, et al. Identifying Maternal Conditions Leading to Gabapentinoid Prescriptions in Pregnancy Using Electronic Health Records from Six European Countries: A Contribution from the IMI ConcePTION Project. Drug Saf. Published online June 13, 2025. doi:10.1007/s40264-025-01565-2 Available from: https://pubmed.ncbi.nlm.nih.gov/40514582/ 
 - Beau AB, Castro EC, Benevent J, et al. Gabapentin and Pregabalin Use in First Trimester of Pregnancy and Risk of Specific Congenital Anomalies: An IMI ConcePTION European Case-Malformed Control Study. Drug Saf. 2026;49(9):1085-1097. doi:10.1007/s40264-026-01672-8
  - Mølgaard-Nielsen D, Mitter V, Lupattelli A, et al. Identification of gestational diabetes mellitus in European electronic healthcare databases: insights from the ConcePTION project. BMJ Open. 2025;15(10):e102343. Published 2025 Oct 5. doi:10.1136/bmjopen-2025-102343. Available from: https://pubmed.ncbi.nlm.nih.gov/41047268/ 

## Publicly available reports based on the ConcePTION pipeline for EMA funded projects 

- Durán, C. E., Messina, D., Gini, R., Riefolo, F., Aragón, M., Belitser, S., Bissacco, C. A., Bots, S. H., de Burgos, A., Carreras-Martínez, J. J., Correcher-Martínez, E., Douglas, I., Garcia-Poza, P., Girardi, A., Herings, R., Hoxhaj, V., Huerta, C., Hyeraci, G., Ientile, V., … Sturkenboom, M. (2023). Rapid Safety Assessment of SARS-CoV-2 Vaccines in EU Member States using Electronic Health Care Data Sources (COVID Vaccine Monitor-CVM study): Final Study Report for WP3 (electronic health record data). Lessons Learned about Methods of Monitoring COVID-19 Vaccine Safety., Utrecht, the Netherlands. Zenodo. https://doi.org/10.5281/zenodo.10093613 
- Martín-Merino, E., Riefolo, F., Vaz, T., Grimaldi, L., & Gini, R. (2023). Covid Vaccines Effectiveness (CoVE) Effectiveness of heterologous and booster COVID-19 vaccination in 5 European countries, using a cohort approach in children and adults with a full primary COVID-19 vaccination regimen. Zenodo. https://doi.org/10.5281/zenodo.7858776
- Sturkenboom, M., Messina, D., Paoletti, O., de Burgos, A., Garcia, P., Huerta Álvarez Consuelo, Llorente, A., Klungel, O., Martin, M., Martinez, M., Martin, I., Overbeek, J., Souverein, P., Swart, K., & Gini, R. (2022). Cohort monitoring of Adverse Events of Special Interest and COVID-19 diagnoses prior to and after COVID-19 vaccination (1.0). Zenodo. https://doi.org/10.5281/zenodo.6762311
- Willame, C., Dodd, C., Gini, R., Durán, C., Thomsen, R., Wang, L., Gedebjerg, A., Kahlert, J., Ehrenstein, V., Bartolini, C., Droz, C., Moore, N., Haug, U., Schink, T., Diez-Domingo, J., Mira-Iglesias, A., Vergara-Hernández, C., Carreras, J., Villalobos, F., … Sturkenboom, M. (2021). Background rates of Adverse Events of Special Interest for monitoring COVID-19 vaccines (2.0). Zenodo. https://doi.org/10.5281/zenodo.5255870 
- Hurley, E., Sturkenboom, M., Poblador-Plou, B., Sanfelix-Gimeno, G., Sanchez, F., Hurtado, I., Rodriguez, C., Jordan, S., Thayer, D., Scanlon, I., Bartolini, C., Limoncella, G., Gini, R., & Nordeng, H. (2021). COVID-19 infection and medicines in pregnancy – a multinational registry based study Medication use in pregnant women with COVID-19: an interim report. Zenodo. https://doi.org/10.5281/zenodo.5775644 
- Hurley, E., Sturkenboom, M., Nordeng, H., & CONSIGN consortium. (2023). COVID-19 infection and medicines in pregnancy – a multinational electronic health records/registry-based study. Zenodo. https://doi.org/10.5281/zenodo.10091496
- Hurley, E., Sturkenboom, M., Poblador-Plou, B., Sanfelix-Gimeno, G., Sanchez, F., Hurtado, I., Rodriguez, C., Jordan, S., Thayer, D., Scanlon, I., Bartolini, C., Limoncella, G., Gini, R., & Nordeng, H. (2021). COVID-19 infection and medicines in pregnancy – a multinational registry based study Medication use in pregnant women with COVID-19: an interim report. Zenodo. https://doi.org/10.5281/zenodo.5775644
- Sturkenboom, M., Klungel, O., Durán, C. E., Riera-Arnau, J., Abtahi, S., Pajouheshnia, R., Hoxhaj, V., Gamba, M., Dodd, C., Alsina, E., Martin-Perez, M., Garcia-Poza, P., Llorente-Garcia, A., Gonzalez-Bermejo, D., Ibánez, L., Sabaté, M., Vidal, X., Ballarín, E., Sanfélix-Gimeno, G., … Erikstrup-Hallgreen, C. (2023). Impact of EU Label Changes and Revised Pregnancy Prevention Programme for Oral Retinoid-Containing Medicinal Products: acitretin, alitretinoin and isotretinoin (2.1). Zenodo. https://doi.org/10.5281/zenodo.8317445 
- Klungel, O., Sturkenboom, M., Abtahi, S., Pajouheshnia, R., Durán Salinas, C., Riera Arnau, J., Dodd, C., Gardarsdottir, H., Souverein, P., Hoxhaj, V., Siiskonen, S. J., Gamba, M., Alsina, E., Huerta, C., Bermejo, D. G., Corominas, D. M., Martín-Pérez, M., Garcia-Poza, P., García, A. L., … Lely, T. (2022). Impact of EU label changes and revised pregnancy prevention programme for medicinal products containing valproate: utilisation and prescribing trends (v3.1). Zenodo. https://doi.org/10.5281/zenodo.7074588 
- Sturkenboom, M., Messina, D., Paoletti, O., de Burgos, A., Garcia, P., Huerta Álvarez Consuelo, Llorente, A., Klungel, O., Martin, M., Martinez, M., Martin, I., Overbeek, J., Souverein, P., Swart, K., & Gini, R. (2022). Cohort monitoring of Adverse Events of Special Interest and COVID-19 diagnoses prior to and after COVID-19 vaccination (1.0). Zenodo. https://doi.org/10.5281/zenodo.6762311
- de Bruin O, Maisonneuve E, Hurley E, et al. Medications Used Among Nonhospitalized Pregnant Women With COVID-19: A Prospective Individual Patient Data Meta-Analysis in Europe and North America. Pharmacoepidemiol Drug Saf. 2026;35(1):e70303. doi:10.1002/pds.70303

[Back to the Table of Contents of this Wiki](https://github.com/IMI-ConcePTION/ConceptionTools/wiki#conceptiontools)

**Introduction**

We experimented our approach within a regional research project in collaboration with the Regional University Hospital Center of the city of Tours, in France. Our goal is to test CaDQM within a real small-sized project.

**Reality description**

The project concerns the preparation and analysis of medical data for the stratification of Amyotrophic Lateral Sclerosis (ALS) patients. ALS is a neurodegenerative disease characterized by the death of motor neurons in the motor cortex and the anterior horn of the spinal cord with a rapidly fatal prognosis in less than 3 years.
While no reliable method is routinely used to establish a diagnosis or propose a prognosis for ALS patients, the general strategy pushes medical researchers to acquire ever more clinical, biological and imaging data and encourages them to resort to artificial intelligence approaches to structure and exploit this multiple data. In the healthcare domain, data preparation is a fundamental upstream work for patient stratification and survival analysis.

**Dataset description**

The source dataset contains demographic, clinical and biological data about 1660 local patients diagnosed with ALS from 1991 to 2022. Patients records were anonymized and exported as CSV files.
The main one describes patients, one line per patient, including general demographics (e.g. sex, dob and profession), diagnosis (e.g. zone, symptoms, age at diagnosis) and also clinical indicators (e.g. ALS-FRS score, body mass index and cardiovascular fitness) periodically measured during medical appointments. The latter are represented via multiple columns instead of time series (35 columns are used for each type of indicator), resulting in a large number of columns (478) with a big amount of null values. The other files describes further clinical and biological results.

**Preliminary work**

A preliminary stratification analysis was carried by a data scientist, who also dealt with data preparation. He did not follow a particular DQ methodology but implemented necessary data profiling and transformation activities within an ETL project. 

**Application of the context-aware data quality management (CaDQM) methodology**

We applied the phases 1 and 2, _DQ Planning_ and _DQ Assessment_, of the CaDQM methodology. They include the first 6 stages of the methodology. The phase called _DQ improvement_ was not executed, which includes the last 3 stages of CaDQM. The results obtained in the executed stages are presented below.

_**STAGE 1 - Elicitation:**_ At this stage, we define the context of the selected dataset by identifying an initial set of context components. Contextual information is collected with the domain experts by performing the following activities:

_Activity 1._ Data at hand selection: The dataset, whose quality will be evaluated, is selected.

> dataset containing demographic, clinical and biological data

_Activity 2._ Organization elements analysis: Among the elements of the organization, the first context components of the data at hand are identified.

> Application domain
> > AP: healthcare

> Users characteristics 
> > UC1: medical researchers

> > UC2: data scientists

> Tasks at hand 
> > TH: the stratification of ALS

> Business rules 
> > BR1: 0 ≤ ALS ≤ 48

> System requirements
> > SR: They are not identified at this stage

> Data quality requirements
> > DQR: They are not identified at this stage

> Data filtering needs
> > FN1: undiagnosed patients are discarded

> Metadata
> > MD: They are not identified at this stage

> Data quality metadata
> > DQMD: They are not identified at this stage

> Other data
> > OD: They are not identified at this stage


_**STAGE 2 - Data Analysis:**_ At this stage, the context components identified in the previous stage can guide this stage. In addition, the context can be updated by identifying new context components.

_Activity 1._ Data profiling: Data characteristics are analyzed by applying data profiling tasks. Patterns and null values are looked for in the dataset. 

_Activity 2._ Data quality estimation: According to the data characteristics, it is possible to estimate the quality of the data at hand. The results of this activity suggest facets of data quality (as completeness, related to the number of nulls identified), that need to be analysed.

_Activity 3._ With the results of the activity 1 and 2, new context components are identified:

> DQR1: date format must be DD/MM/YYYY
 
> DQR2: biological values with many null values are discarded

> DQR3: each patient must have at least 5 medical appointments

> DQR4: possible values for diagnosis zone are: Spinal, Bulbar and Respiratory

> DQR5: appointment dates (represented in several continuous columns) must be increasing

> DQR6: ALSSFR scores (also represented in several continuous columns) must be decreasing, and R7: outliers must be discarded


_**STAGE 3 - User Requirements Analysis:**_ Activities of this stage (questionnaires, evaluation forms, interviews or/and meetings), are not executed because doctors felt not able to express requirements, but they participated to data analysis (stage 2) by answering our questions. So a data-based approach was applied. 


_**STAGE 4 - DQ model definition:**_ We define a data quality model according to the context. For this, the following activities are executed.

_Activity 1._ DQ dimensions selection: We selected DQ dimensions based on the context components and on the results obtained at the Data Analysis stage. Initially, the context components suggests 3 dimensions: 

> Accuracy: from DQR1 and DQR4

> Completeness: from FN and R2 

> Consistency: from BR1, DQR3, DQR4, DQR5, DQR6

_Activity 2._ DQ factors selection: In particular, a detailed analysis of the context components is performed at this activity. It allowed us to select more specific facets, called DQ factors, of each DQ dimension. 

> For Accuracy: Syntactic accuracy from R4, and Precision from R1

> For completeness: Density from FN and R2

> For Consistency: Domain integrity from BR1 and R4, Intra-relation integrity from R5 and R6, and Inter-relation integrity from R3

_Activity 3._ DQ metrics definition: For each DQ factor, it is possible to define a set of DQ metrics. 

A DQ metrics definition is presented below. 

> Metric name: checkDomainRule

> Description: This DQ metric evaluates whether a value verifies a business rule.

> <influenced by> Ctx. comp.: BR1 (0 ≤ ALS ≤ 48)

> Granularity:                Value

> Result domain:              {0, 1}

> Parameter types:            Strings, Integers

Note that the granularity of this DQ metric is value, because we measure the quality of a data item.

_Activity 4._ DQ methods implementation: Each DQ metric can be implemented by several methods. These measuring methods can take parameters from the context components. Next we present the pseudo-code of one of the methods, called **CheckDomainRule**. This method checks whether values of a numerical attribute are within a given range. It is used to check whether business rule BR1, a context component, is satisfied. 

**checkDomainRule(T:tableName, A:attributeName, MIN, MAX:integer){**

> @The method name

> metId = “checkDomainRule”

> @Obtains key attribute from table metadata

> K = getKeyAttribute(T)

> for each tuple in T{

> > @Checks domain rule

> > DQvalue = (MIN ≤ tuple[A]) and (tuple[A] ≥ MAX)

> > @Gets tuple identifier

> > tupleId = tuple[K]

> > @Gets system timestamp

> > timestamp = getDateTime()

> > saveDQMetadata(metID, T, A, tupleId, timestamp, DQvalue)

> }

**}**

Finally, the DQ model includes 3 DQ dimensions, their DQ factors (5 different), and several DQ metrics and measurement methods, whose implementation was carried out by Imen Haddar. Measurement methods were implemented in Python within a Jupiter notebook. They can be consulted at the following link: 

> [Implementation of DQ metrics by Imen Haddar.](https://github.com/imen2000/pfe_on/tree/main)

_**STAGE 5 - DQ measurement:**_ This stage executed the measurement methods, collecting DQ metadata which was stored in a database designed for this purpose.

_Activity 1._ DQ metrics execution: The execution of the DQ methods and the storage of the results obtained (DQ metadata) was also an activity carried out by Imen Haddar. These results can be consulted at the following link:

> [Storage of DQ metadata by Imen Haddar.](https://github.com/imen2000/pfe_on/tree/main)

_**STAGE 6 - DQ assessment:**_ This stage was performed based on DQ metadata and reference values (e.g. R3 asks for at least 5 appointments). DQ assessment results helped to identify improvement needs. Based on this a preliminary improvement plan was defined (execution of the last phase of our methodology), and will be implemented within an ETL tool.


**RESULTS obtained with CaDQM**

The application of the first 2 phases of CaDQM, DQ Planning and DQ Assessment, with an explicit use of context allowed a more robust analysis of data, leading to the identification of more DQ problems, compared to the preliminary work of the data analyst. In particular, having the data context helped in the execution of data profiling tasks, since it allowed the identification of relevant data and the establishment of priorities among them. Furthermore, the use of CaDQM allowed the definition of a DQ model funded on context, which perfectly documents DQ assessment goals and is a valuable input for the setting and implementation of an improvement plan. Although doctors do not explicitly stated DQ requirements, they valued data analysis results and validated (and complemented) the obtained context components and the DQ model that resulted. Once the improvement phase finished, a new stratification analysis will be performed, allowing for more user feedback.

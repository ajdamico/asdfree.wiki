### Survey of Household Economics and Decisionmaking (SHED)

https://www.federalreserve.gov/consumerscommunities/shed.htm

	library(PracTools)
	
	library(haven)

	tf <- tempfile()

	shed_url <- "https://www.federalreserve.gov/consumerscommunities/files/SHED_public_use_data_2025_(STATA).zip"

	download.file( shed_url , tf , mode = 'wb' )

	shed_tbl <- read_stata( tf )

	shed_df <- data.frame( shed_tbl )

	names( shed_df ) <- tolower( names( shed_df ) )

	# matches the 1.14 on
	# https://www.federalreserve.gov/publications/2026-economic-well-being-of-us-households-in-2025-description.htm
	PracTools::deff( shed_df[ , 'weight_pop' ] , type = 'kish' )

	shed_design <- svydesign( ~ 1 , data = shed_df , weights = ~ weight_pop )


### Household Finance and Consumption Survey (HFCS)

https://www.ecb.europa.eu/stats/ecb_surveys/hfcs/html/index.en.html

https://github.com/pierre-lamarche/Household-Finance-and-Consumption-Survey/blob/master/2.%20Compute%20statistical%20tables%20(with%20SEs).R

### commercial building energy consumption survey

https://www.eia.gov/consumption/commercial/data/2018/index.php?view=microdata


### cnef cross national equivalent file

### understanding society: the uk household longitudinal survey (heir to british household panel survey)

https://www.understandingsociety.ac.uk/documentation/access-data/

https://beta.ukdataservice.ac.uk/datacatalogue/studies/study?id=6614

### Household, Income and Labour Dynamics in Australia Survey (HILDA)

https://dataverse.ada.edu.au/dataverse/DSSLongitudinalStudies

### Generations and Gender Survey (global NSFG?)

https://www.ggp-i.org/generations-and-gender-survey/

### monitoring the future survey

https://www.icpsr.umich.edu/web/NAHDAP/series/35

### NSF family of surveys

https://ncses.nsf.gov/explore-data/microdata

https://ncsesdata.nsf.gov/datadownload/

### NSOAAP

Evaluation@acl.hhs.gov said NSOAAP microdata (AGID 2.0 site to be launched) soon
https://agid.acl.gov/

### Survey and Diary of Consumer Payment Choice 

https://www.atlantafed.org/banking-and-payments/consumer-payments/survey-and-diary-of-consumer-payment-choice/2023-survey-and-diary#Tab3

### SURVEY OF CONSUMER EXPECTATIONS 

https://www.newyorkfed.org/microeconomics/sce#/


### National Couples’ Health and Time Study

https://pop.umn.edu/data/nchat


### reverted publications

https://github.com/ajdamico/asdfree/tree/master/unpublished%20metadata

### knhanes

publicly available from cdc korea

### National Mortgage Database Program

https://www.fhfa.gov/programs/national-mortgage-database-program

### Surveys of Consumers

http://www.sca.isr.umich.edu/


### National Survey of Organ Donation Attitudes and Practices

https://data.hrsa.gov/topics/health-systems/organ_donation_opinion_survey-data

### future of families & child wellbeing study

ffcws.princeton.edu


### Survey of Working Arrangements and Attitudes

https://wfhresearch.com/gswadata/
https://wfhresearch.com/data/

### pregnancy risk assessment monitoring system

https://www.cdc.gov/prams/index.htm

### wikitext-103 dataset

https://developer.ibm.com/exchanges/data/all/wikitext-103/

### National Data archive on child abuse and neglect

[ndacan@hhs.gov](mailto:ndacan@hhs.gov)

### Generations and Gender Survey

https://www.ggp-i.org/data/

### national youth tobacco survey

### california healthy kids survey

### National Study of Long-Term Care Providers

https://blogs.cdc.gov/nchs/2021/09/02/6047/

### https://dataverse.unc.edu/

### two surveys from the National Sample Survey Organization 

Investment and Debt Survey - Rural data

The situation assessment survey in 2013 and 2019


### national study of caregiving

https://nhats.org/researcher/nsoc

### national household food acquisition & purchase survey

https://www.ers.usda.gov/data-products/foodaps-national-household-food-acquisition-and-purchase-survey.aspx


### national ambulatory care data (namcs/nhamcs)

https://www.cdc.gov/nchs/ahcd/



### Health Information National Trends Survey (HINTS)

https://hints.cancer.gov/

### baby's first years study project

### fdic national survey of underbanked & unbanked

https://www.fdic.gov/analysis/household-survey/index.html

### german longitudinal election study (gles)

https://www.gesis.org/en/institute

### peru national household survey on living conditions and poverty (enaho)

### zambian living conditions monitoring survey (lcms)

### comparative study of electoral systems (module 5)

### italian household survey: istat

### us census demographic high frequency surveys

4 of them: household pulse, school pulse, household panel, military panel



### brazil mortality information system

https://ghdx.healthdata.org/series/brazil-mortality-information-system-sim

### spanish survey of household finances

https://www.bde.es/wbe/en/estadisticas/temas/encuestas-hogares-individuos/encuesta-financiera-familias/

### nepal chitwan valley family study

###  uruguay: continuous household survey (chs)

### review nassda for additional datasets

https://nassda.org/

### annual survey of refugees

https://www.acf.hhs.gov/orr/programs/refugees/annual-survey-refugees

### the world bank's Living Standards Measurement Study: High-Frequency Phone Surveys

Initially motivated by the COVID-19 pandemic, high-frequency phone surveys have been rolled out rapidly across low- and middle-income countries with otherwise limited past experience with phone-based data collection. In view of the slow-down in face-to-face survey data collection, phone surveys, have fulfilled important gaps in evidence and knowledge regarding the impacts of and responses to the pandemic. Now in the third year of the pandemic, phone surveys continue to respond to evolving data needs not only regarding the COVID-19 pandemic but also emerging, large-scale, covariant health and economic shocks. This presentation will provide an overview of the World Bank Living Standards Measurement Study (LSMS)’s program on longitudinal high-frequency phone surveys, which have been implemented in Burkina Faso, Ethiopia, Malawi, Nigeria, Tanzania and Uganda since April 2020 by the respective national statistical office (NSO) in each country. Each phone survey relied on a pre-COVID-19 household survey as a sampling frame, and except in the case of Burkina Faso, the sampling frame was the existing longitudinal face-to-face survey that has been supported by the LSMS. The presentation will share the design- and implementation-related experience to date; a summary of selected research based on longitudinal phone and face-to-face survey data; and future LSMS plans regarding data collection and methodological research pertaining to phone surveys/mixed mode data collection in longitudinal household surveys.


### The Mexican Health and Aging Study: Its Potential for National and Cross-National Research on Aging

The Mexican Health and Aging Study (MHAS) follows a sample of adults aged 50 and older with national and urban/rural representation from Mexico (n~15,000). Wave 1 was completed in 2001 and wave 6 in 2021. Sample refreshers were added in 2012 and 2018 to once again represent adults aged 50 and older. MHAS is one of the sister studies of the U.S. Health and Retirement Study (HRS) and applies similar core survey protocols and instruments adapted to the Mexican context.

The study now supports ancillary studies, including sub-samples for physical performance, detailed cognitive function (applying the harmonized cognitive aging protocol HCAP), and with blood and saliva biomarkers for genetics, and hair for metal exposures. The study data bases have been linked to other data at the community level, including historical population census variables, health services census, air pollution from monitoring stations, mortality rates, and social
programs enrollment.

The study is supported by the National Institute on Aging in the United States (grant AG018016) and the Statistical Bureau (INEGI) in Mexico. Data sets and documentation are available free of charge in [www.MHASweb.org](http://www.mhasweb.org/) in English or [www.ENASEM.org (http://www.enasem.org/) in Spanish. The website includes a search engine for a list of more than 300 publications that have used the databases.



### bangladesh integrated household survey

https://www.ifpri.org/publication/bangladesh-integrated-household-survey-bihs-2018-2019


### census tiger shapefiles

https://www.census.gov/geo/maps-data/data/tiger.html

with this in mind.. https://github.com/davidbrae/swmap/issues/9

https://journal.r-project.org/archive/2016-2/walker.pdf



### national survey of children with special health care needs

https://www.cdc.gov/nchs/slaits/cshcn.htm
looks very similar in structure to nsch

### national electronic injury surveillance system (neiss)

http://www.cpsc.gov/en/Research--Statistics/NEISS-Injury-Data/


### european time use surveys

https://www.mtusdata.org/mtus-action/samples

### enquete emploi en continu

https://www.insee.fr/fr/statistiques/2415511

### understanding america study

### global aging studies

https://g2aging.org/survey-overview
https://g2aging.org/index.php?section=page&pageid=18


### the family history of incarceration survey and perhaps others from cornell

https://ropercenter.cornell.edu/ipoll/study/31115615
https://ropercenter.cornell.edu/
https://cedatos.com/

### shed

https://www.federalreserve.gov/consumerscommunities/shed.htm

### american family health study

https://afhs.isr.umich.edu/about-the-study/news/

### india human development survey

https://ihds.umd.edu/ round 3 expected late 2024




### dominican republic central bank survey of income & expenses

https://stackoverflow.com/questions/76683422/how-to-make-properly-designed-survey-objects

https://cdn.bancentral.gov.do/documents/estadisticas/encuesta-de-gastos-e-ingresos/documents/ENGIH_2018.pdf?v=1689359502661



### microsoft open research datasets

https://www.microsoft.com/en-us/research/blog/announcing-microsoft-research-open-data-datasets-by-microsoft-research-now-available-in-the-cloud/


### hud pums

https://www.huduser.gov/portal/pumd/index.html

https://www.huduser.gov/portal/pdrdatas_landing.html#dataset-title

the public housing program building shapefile and anusha.ban@slu.edu has analyzed this and created a map

https://hudgis-hud.opendata.arcgis.com/datasets/HUD::public-housing-buildings-2/about

### seer

https://datacommons.cancer.gov/data/key-datasets

Hello SEER*Stat Users,

We have just released US Mortality databases including 2015 deaths and Vintage 2016 US Population databases in SEER*Stat.  All Client-Server users now have access to these data within SEER*Stat.

The new databases are not currently linked to any county attribute data.  New county attribute data will be made available soon and will be linked to the county-level mortality and population databases.  This will include a new set of time-dependent county attributes, which will include a Yost SES index score.  Client-server users access will automatically be updated when the attributes are available.  No email notification will be sent when this occurs.

The Vintage 2016 US population data (with populations through 2016) are also now available on the seer website:  https://seer.cancer.gov/popdata/.

Lastly, within the next week, two new standards for age-adjustment will automatically be added for all users in client-server mode.   These are the 2011 Canadian Standard Population and the European (EU-27 plus EFTA 2011-2030) Std Million.

Regards,
Steve

SEER*Stat Technical Support
IMS, Inc.
seerstat@imsweb.com


### review agricultural surveys

http://www.cas.miamioh.edu/statsandstories/archives44.html

### urban hrms

http://hrms.urban.org/survey-instrument/index.html



### eurobarometer public opinion microdata

http://ec.europa.eu/COMMFrontOffice/PublicOpinion/index.cfm/Survey/getSurveyDetail/instruments/STANDARD/surveyKy/2098

### taxsim

http://users.nber.org/~taxsim/

### health behaviour in school-aged children

http://hbsc.org/

### consumer pyramids survey of india

http://www.icpsr.umich.edu/icpsrweb/DSDR/studies/36782?utm_source=Ann&utm_medium=FB-TW&utm_campaign=CPS2014-release

https://dupri.duke.edu/research/center-monitoring-indian-economy-cmie-data

### british constituency dataset

### European Health Interview & Health Examination Surveys Database

https://hishes.wiv-isp.be/index.php?hishes=home

### rand surveys

http://www.rand.org/pubs/tools.html

### nces surveys

datasets to add are https://nces.ed.gov/training/datauser/


more datasets to review at http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0158120

### bjs public surveys

### employer-household dynamics

https://lehd.ces.census.gov/data/

### election & polling datasets (both surveys & state microdata)

https://www.loc.gov/rr/program/bib/elections/statistics.html


### national health & aging trends study

https://www.nhatsdata.org/Project/PubUseFiles.aspx

The National Health and Aging Trends Study (NHATS) is pleased to announce that Round 6 final data files are now available at [www.nhatsdata.org](http://www.nhatsdata.org/). Updated Sample Person (SP), Other Person (OP), and Tracker files are available in both SAS and Stata formats. Updated documentation, including a revised User Guide, a technical paper on round 6 weights, revised crosswalk between the instruments and the codebook, and a crosswalk of changes from the beta to final version, can be found on our website http://www.nhats.org/.

### USPS data - everything available from the postal service

possibly overlaps with hud -- https://www.huduser.gov/portal/datasets/usps.html








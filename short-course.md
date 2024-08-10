## 1. TITLE OF PRESENTATION

Analyze Survey Data for Free (http://asdfree.com/)

Public Microdata From An Easy to Type Website


## 2. NAME(S) AND ADDRESS(ES) OF INSTRUCTOR(S)

_List by presentation order. Email and office phone and fax numbers are to be included. It is essential that the Education Department at ASA is notified of any changes that occur between the time of submission and the time of presentation._

Anthony Damico


## 3. ABSTRACT

_Provide an abstract not to exceed 200 words of the proposed course including the prerequisite for the anticipated audience. If the course is selected, this abstract will be used for advertising purposes in the registration material and on the JSM web site. Prerequisite knowledge or assumptions regarding the background of the attendees must be included in the abstract. If the abstract is more than 200 words, it will be edited by ASA._

Governments, NGOs, and other research institutes spend billions of dollars each year collecting demographic, economic, and health information about their populations.  These efforts form the basis of many official reports, academic journal articles, and public health surveillance systems, each of which motivate public policy or inform the public to varying degrees.  Though dependent on the sensitivity of the topic, these sponsoring organizations often publish household-level, person-level, or company-level datasets alongside their final, summary report.  This response-level data (commonly known as microdata) allows external researchers both to reproduce the original findings and also to more deeply focus on segments of the population perhaps not discussed in the data products released by the authors of the original investigation.  For example, the Census Bureau publishes an annual report, "Income and Poverty in the United States" with a series of tables, and also a database with one record per individual within each sampled households.  While the Bureau helpfully provides many different cross-tabulations of their results, an external researcher might find utility in this dataset by investigating other groups (such as different age cutoffs or dollar thresholds), and so the public microdata files allow continued research where it otherwise might end.  The website http://asdfree.com/ offers obsessively-detailed instructions to analyze a wide variety of publicly-available datasets using the R language.  This resource generally contains three core components, each with step-by-step instructions: (1) Download automation or data acquisition; (2) Helpfully-noted analysis examples; (3) Replication of published estimates to prove correct methodology.


## 4. OUTLINE

_Provide a detailed outline of the entire program. Describe what will occur during each segment. DO NOT INCLUDE chapters of an upcoming book. Provide a description of the target audience._

### Target Audience:

Researchers interested in conducting original research with the extremely rich and varied amount of public data available.  This course could be of interest to anyone hoping to learn more about quantitative research, economics, public policy, demography, or any other field reliant on social statistics to better understand individuals and businesses.

Both beginner or advanced R users are welcome, however some understanding of R syntax will be helpful depending on the complexity of the microdata chosen.  The instructor will attempt to guide participants toward datasets appropriate for their coding skill level.



### 30 minute lecture introducing complex sampling:

1. The NHANES mobile examination center performs in-person dental examinations and blood labs on a representative sample of the country but not a simple random sample of the country

2. In-person interviewers administer the Consumer Expenditure Survey and the American Time Use Survey by instructing respondents how to record every expenditure into a ledger, every ten minutes into a journal, respectively.  Both of these result in representative samples, but neither are simple random samples.

3. The American Housing Survey visits each selected housing unit, collecting information with Computer-Assisted Personal Interviewing on both occupied and unoccupied housing units.  Again, this allows for a dataset that generalizes to the country without being a simple random sample.

Fundamentally, a complex sample survey aims to save money on the transportation costs of its interviewers by sampling geographies first and then people (or businesses or structures) within the geographies.  So instead of sampling individuals nationwide, a survey administrator samples twenty towns and cities across the country, and then within those geographic areas, again samples multiple individuals.  Nationwide, everyone still has the same probability of being sampled, but once the first stage of sampling occurs - when geographies are sampled - then suddenly the residents of those sampled geographies have a much higher probability of inclusion and everyone else's inclusion probability goes to zero.  But now, instead of sending an in-person survey team to ten thousand different interviews across the country, they'll only need to travel to twenty.  Suddenly, the survey interviewer transportation budget looks much nicer.

	
### 15 minute discussion of experience with datasets:
	
Selecting from the list of available datasets on http://asdfree.com/, course participants will discuss any publication history or experience using any of these datasets, and what research questions they have answered (or would like to answer) with any of the datasets (_instructor will take notes for post-break discussion_)


### 45 minute whole class review of one single http://asdfree.com/ entry:

The participants might collectively agree on which dataset they have most familiarity with or interest in.

Each dataset presented on this website includes three major components:

1. Download automation or data acquisition

2. Helpfully-noted analysis examples

3. Replication of published estimates to prove correct methodology

The instructor will walk through each of these segments for one dataset, with participants testing out the same R code on their local laptops

Given the high similarity of the structure of each dataset on http://asdfree.com/, participants will ideally quickly understand that once they are able to get started using any of these entries, it's quite simple to apply the same knowledge to *all* of these entries.



### BREAK FOR SNACKS!
	

### 30 minute discussion of research goals across surveys

Prior to break, all participants have shared one research question or topic that they are professionally interested in.  Now instructor will discuss appropriate datasets for those research questions.  This segment of the course will be somewhat reliant on my own professional knowledge of these different datasets.

As an example, if a participant mentions interest in health insurance coverage in the United States, the instructor might note which surveys to examine and also briefly remark on their strengths and weaknesses:

* SIPP interviews individuals every year for multiple years, and asks about every single month of coverage

* CPS interviews individuals with the full ASEC one time, asking for health insurance at the point of interview and also monthly through the prior year.  CPS also asks many labor force questions.

* NHIS asks about health insurance only at the single interview, but also asks many health status and health behavior questions

* BRFSS asks about health insurance only at the single interview, but also asks many health behavior questions

* Many other surveys ask about health insurance (perhaps go down the list) but some do a better job than others at distinguishing Medicare from Medicaid from Obamacare from Employer-Sponsored Insurance and also some surveys do a better job than others at understanding any gaps in coverage

			
### [remaining time] hands-on session

Selecting any dataset from the list of available datasets on http://asdfree.com/, participants will follow a single entry from start to finish.



## 5. LEARNING OUTCOMES: The following must be included in your proposal:

_(a) Learning outcomes (performance objectives): The proposal must include a clear and concise statement of intended learning outcomes for the course. Learning outcomes are statements that identify what knowledge, skills and/or attitudes attendees are expected to accomplish/demonstrate as a result of the course. The attainment of the stated learning outcomes will be assessed as part of the CE Course evaluation process at the conclusion of the course so it is imperative that the presenter teach to these objectives._

Participants will ideally complete this course with the ability to explain why governments and other organizations fund complex sample surveys rather than drawing simple random samples.  Participants will also feel confident reproducing the published statistics directly using publicly available microdata.  And given the high similarity of the structure of each dataset on http://asdfree.com/, participants will ideally quickly understand that once they are able to get started using any of these entries, it's quite simple to apply the same knowledge to *all* of these entries.



_(b) Content and instructional methods: The presenter must include a description of course content and instructional strategies based on the learning outcomes (performance objectives)._

This hands-on course will begin with a powerpoint-free discussion of the motivations behind survey methodology, followed by a mix of discussions of the wide breadth available public data and also time to test out this three-step syntax while having its author present and available for questions.


## 6. INSTRUCTORS(s)

_Paragraph highlighting instructor’s background and experience with subject. DO NOT include resumes and/or curriculum vitae._

Anthony Damico is an Independent Consultant who conducts data analysis for health care policy research. He has published in peer-reviewed policy and methods journals using the R, SAS, Stata, and SUDAAN statistical programming languages.  Prior to becoming an independent consultant, he was with the Kaiser Family Foundation in Washington, D.C.  Anthony holds a Bachelor’s degree in Mathematics from Oberlin College and a Masters in Health Policy from Johns Hopkins University.


## 7. AUDIO-VISUAL EQUIPMENT

_Each presentation will be provided with one screen, one data projector and one lavaliere microphone. A flip chart and second screen are available at no extra charge upon request. Presenters desiring additional AV equipment are responsible for additional equipment expense. Details are available upon request._

Presenter will just need a projector and wifi for laptop

Participants will need a laptop with wifi and R installed

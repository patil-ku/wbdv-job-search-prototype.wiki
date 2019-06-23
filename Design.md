# UML Representing the relationships.
![UML Design](https://github.com/patil-ku/wbdv-job-search-prototype/blob/master/Resources/WebDev%20Final%20Project%20UML.jpeg)
## User to User Relationship
The project supports a user to user relation. This feature is achieved after the user registers on the portal these users on the website are allowed to follow each other using the search user functionality of the website.
Once a user has followed another user they can validate the user to user relation established between them in their profile section. 
Under the profile window, the student can see the users that he has decided to follow and the users that are following them
Recruiters can see all the students which they have marked as selected candidates.
## User to Domain Object Relationship
The project supports this criterion as the users on the website once registered has different roles around the domain objects which are “JOBS” and the “COMPANY”
The recruiter once registered on the website can use his profile section tab to create a new job on the application portal. This job is saved in the local relational database and concat with results of the third party GitHub job api while searching from the homepage.
The student on the website can search and filter jobs using companies once they have shortlisted a certain job they can save this job to their profile for completing the application process in the future.
## Domain to Domain Object Relationship
The project Supports the requirement as the two domain objects “Jobs” and “Company” relate to one other. One company can have multiple jobs of different profile mapped to it.
Steps - 
* As a recruiter login to the website 
* Go to the profile section
* Click on add job 
* Create a job and save details the job is now mapped to a company and could be searched by students using company profiles.
* Click on all added jobs on the recruiter's profile and delete a job to drop the mapping.
## One to Many Relationship
The project supports the requirement as the two users (Students and recruiters) and the two domain objects (“Jobs” and “Company”)  relates to one other. 
Each student on the website can save multiple jobs to their profile. These jobs can be searched using the skill search functionalities or using the search based on the companies.
Each recruiter can add more than one job to the website may be of different companies or of the same company having different profiles.
#### Steps (Recruiter) - 
* As a recruiter login to the website 
* Go to the profile section
* Click on add job 
* Create a job and save details the job is now mapped to a company and could be searched by students using company profiles.
* Click on all added jobs in the recruiter's profile and delete a job to drop the mapping.
#### Steps (Student) - 
* As a Student login to the website 
* Search for a job using the basic search function on the home tab, or you can do a more refined search using the search based on the companies.
* Once you find an appropriate job click on “Add job to Profile” and the job is mapped to a student
* To delink the relation go to the student profile section
* Click on all saved jobs 
* Click on remove job button.

## Many to Many Relationship
The project has one many to many relations between Jobs and the Students. A student can save many jobs and one job can be saved by many students. 

* * Search for a Job based on Skill (Python) and Location(Python).
* Make sure you are logged in (alice alice)
* Select the first job that appears, and on the right section scroll all the way down and click on “Add Job to Profile”.
* To verify that the job was added, navigate to the profile page (second last tab - Top right corner) and check under “All Saved Jobs”
* You can add another job in this profile the same way. Please note the names of the jobs you are selecting.
* After this is done, logout and login as another user ( frank frank) and repeat the steps.
* Please ensure that you are saving the same jobs
* You can check if the jobs were added in Franks profile.

# Internie
This app matches potential interns to software companies who are looking to fill internship positions.
​
## Audience
Students looking for opportunities to gain experience in software fields. Employers seeking skilled software engineer interns.
​
## Experience
A user looking for an internship opens the app, creates a profile, and finds matches with companies who are interested in them. A user looking for interns opens the app, creates a company profile, writes posts about available internship positions at the company, and is matched with interns with the required skills for the job.

# Technical
## Models
* Intern
  * name: String
  * age: Int
  * email: String
  * phone: String
  * address: String
  * city: String
  * state: String
  * zipcode: String
  * skills: [String: bool]
  * projects: String
  * links: String
* Employer
  * name: String
  * email: String
  * phone: String
  * address: String
  * city: String
  * state: String
  * zipcode: String
  * website: String
​
## Views
* InternInterestStar is a subclass of UIButton
​
## Controllers
* LaunchViewController
* InternRegistrationViewController
* EmployerRegistrationViewController
* InternMainViewController
  * InternJobPostViewController
* EmployerMainViewController
  * CreateJobPostViewController
  * JobPostInternMatchesViewController
    * InternProfileViewController
​
## Other
* Firebase
​
# Daily Milestones
## Tuesday - Started Coding
[List of tasks needed to be complete]
- Firebase
- Launch Page (UI and Code)
- Registration for Interns (UI)
- Registration for Employers (UI)

## Wednesday - Usable Build
[List of tasks needed to be complete before you can start user testing]
- Employer Home Page (UI)
- Create Job Post Page (UI)
- Job Post Intern Matches Page (UI)
- Registration for Interns (Code)
- Registration for Employers (Code)
​
## Thursday - Finish Features
[List of tasks to complete the implementation of features]
- Intern Home Page (UI)
- Job Post Description Page (UI)
- Intern Profile Page (UI)
- task 3
- [...]
​
## Friday - Polish
[List of tasks needed to polish and ship to the app store]
- task 1
- task 2
- task 3
- [...]
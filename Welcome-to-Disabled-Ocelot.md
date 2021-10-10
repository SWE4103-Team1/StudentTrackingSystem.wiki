# Welcome

Ocelot is a student Tracking System [computer-aided audit tool](https://en.wikipedia.org/wiki/Computer-aided_audit_tools) that helps course advisors and coordinators track student progress, student schedules, and enrolments. This project is done in collaboration with The University of New Brunswick ([UNB](https://www.unb.ca/fredericton/engineering/undergrad/swe/)), and is part of the Software Quality and Project Management course syllabus. This project uses [Python (3.X)](https://en.wikipedia.org/wiki/Python_(programming_language)), and the open source web framework, [Django](https://en.wikipedia.org/wiki/Django_(web_framework)). [Jenkins](https://www.jenkins.io) is the tool used for unit testing, and task board management is performed through [Trello](https://trello.com).

# Features of Ocelot

* Specific permissions in register/login, (advisor vs coordinator varies access).
* A formal data model created from extracted .txt data provided by UNB.
* A login page, including email, password for safety precautions.
* Student counts, based off co-op, specified courses, semesters, programs, and rank.
* Advisors are capable of listing grade distributions by course and by area.
* An advisor can generate a course matrix with grades, so student paths/graduate eligibility can be determined with a visual tool.
* An advisor can generate a textual audit to see progress of students courses taken, compared to the courses needed.
* A transcript is generated headed with the student/student ID. Transcript includes courses with course code, name, semester, section, credit hours, and grades received.
* Automated emails regarding student progression audits.
* Student enrolments by area, showing capacitance.




# Product Requirements
"Engineering professors at UNB would like an easy way to track student progress, student schedules, and enrollments. They need a way to take raw data from text files provided by a university-wide reporting system and output program specific reports. Three types of users will use the system. Program Advisors need to be able to produce individualized student progression audits (along with automated email messages), and individualized student schedules. Program Coordinators need to produce reports listing students by rank (FIR, SOP, JUN, SEN) and reports that count students for varied groups (eg those in each rank, those enrolled in co-op, those starting in SJ, those in specific courses, those in specific groups of courses of courses etc). Accreditation Coordinators need to produce other reports necessary for engineering program accreditation documentation (ex Grade Distribrutions, enrollment statistics etc.). Since the application will be used by multiple programs (SWE, ME, EE, GGE, CHE, and CE) they would prefer it to be a web-based interface, but only 1 program coordinator will have access to the raw data files, so loading the data must be restricted to that one user. If the system is made sufficiently secure, Students could also use it to run unofficial audits of their own progress."

# Version Numbers
* First version has not been released yet.



# 1 Introduction  
This document gives a detailed design of a Web-application to register candidates for a major examination(like - HPSTSE). App provides 3 level of accessibility - Students, Principals, Examination Admin.

## 1.1 Design Overview
The project uses LAMP stack. It provides easy to use UI designed with HTML, CSS, JavaScript which interacts with the Apache server to respond to the requests, store necessary data in a relational database of MySQL and respond accordingly.

## 1.2 Intended Audience
This document is intended for programmers and testers.

## 1.3 References
[Linux](https://www.kernel.org/doc/html/latest/)  
[Apache](https://httpd.apache.org/docs/)  
[MySQL](https://dev.mysql.com/doc/)  
[PHP](https://www.php.net/docs.php)  


# 2 Detailed Design
## 2.1 Architecture
![architecture](https://github.com/dipanshu231099/HP-STSE/blob/master/public/images/architecture.png)

## 2.2 Interfaces/Workflow
### Registration
- Student register for an account with a email-address
- OTP is sent to student over registered email with PHP Mailer which need to be filled in form along with some necessary details, and his/her school registration id to prevent spamming.
- Contraints on fields of form are put through HTML and JavaScrpit.
- Form is submitted via "POST" method to prevent illegal access to data
- Details are added to RDBMS table for students.

### Login
- Individual(Student/Principal/Admin) login into the respective login interface.
- Email and password are verified by querying the database.
- Session variables are used to store login session, user type and email.

### Dashboard
- 3 types of users have their respective dashboards to easily select and perform their tasks

### Application Form
- This form takes as input all necessary fields specified in HPSTSE form.
- Form constraints are achieved with HTML, JavaScript
- Details are added to RDBMS table for applications.

### Approval of application by School
- Schools receive the application form of the students linked to that school and can view all applications by status achieved by querying the database with status field.
- If Principal approves the application, status of the application is updated in database, admin receives the application for approval and student is sent a mail with PHPMailer about the update.
- If Principal rejects the application, reason/reasons of rejection are taken as feedback from Principal, status of application is updated accordingly and a mail is sent to student with PHPMailer with the reasons why his/her application was not approved.

### Approval by Admin
- If admin approves application, the student is sent a mail with PHPMailer that his/her application is accepted and is eligible to sit in examination.
- If admin rejects application, reason/reasons are taken as feedback and the student is sent mail via PHPMailer informing him/her about the same with reasons.


# 3 Libraries/Frameworks/Services
- [Bootstrap 4.0](https://getbootstrap.com/docs/4.0/getting-started/introduction/) (and dependencies - Jquery, Popper.js) - through CDN, for Frontend design
- [PHPMailer](https://github.com/PHPMailer/PHPMailer) - Mailing with PHP
- [Google SMTP server](https://www.digitalocean.com/community/tutorials/how-to-use-google-s-smtp-server) - Mailing with TLS(Transport Layer Security)


# 4 External Data
## 4.1 Database
### Tables
- Admin, Schools, Students_[year], Students_Application_[year] , Exam_Centers where [year] is corresponding year of examination

- Students_[year] - Email-id is primary key
- School - ID assigned by Admin is the primary key
- The tables description of "Schools" table<br>![](https://github.com/ayushman2001/ADP_2019/blob/master/SCHOOL.png)
- The tables description of "Admin" table<br>![](https://github.com/ayushman2001/ADP_2019/blob/master/admin.png)
- The tables description of "Students_2020" table<br>![](https://github.com/ayushman2001/ADP_2019/blob/master/Students_2020.png)
- The tables description of "Schools_Application_2020" table<br>![](https://github.com/ayushman2001/ADP_2019/blob/master/Students_App_2020.png)
- The tables description of "Exam_Centers" table<br>![](https://github.com/ayushman2001/ADP_2019/blob/master/examC.png)
- Various Procedures like Allot_pref_centers() , Allot_rem_centers() are written to allocate examination centers as per preference given by the student. If two or more student asked for same place then allocation is done on first come first serve basis.  


### Scalability  
Students_[year] and Students_Application_[year] tables will be made for respective years for faster queries. Old tables can also be deleted if Admin wish to reduce storage requirement.

### E-R model
![ER model](https://github.com/dipanshu231099/HP-STSE/blob/master/public/images/ER-model.png)

# 5 Performance
- Scalability of application can be achieved by various means like - sharding and caching of database, multiple servers with load balancer but in lack of access to custom architecture we are bound to use the provided services.
- Database design tries to achieve scalability by making Students table for each year to reduce query time.
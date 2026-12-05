## Hospital-Patient-Management

## Shape of the System

  The shape of system i would like to go for, for my web application is a Modular 
Monolith system. A Modular monolith system is a arichtecture parttern that the entire 
application is built in one single pprogram, while keeping it code sorted into 
seperate organized folders to avoid confusion.

     MY reason of picking this system is because it is very suitable as the hospital 
  system is in one single application. it is as well easier to build as everything is 
  in one server and database, its very straight foward and organized.
  
      Another reason i pick this system is that my features like booking 
      appointments,live queing, schedules etc, can stay in their own unique folder preventing a mess and keeping things organized.
     
         One unique feature from the modular monolith systems is that, as the 
         hospital grows it is bound to experience heavy traffic on waiting rooms and 
         live queings, so we can lift that one compartment into its own server 
         without rewritting the rest of the application, making it easier to expand and grow.


## Database Decision and Hosting Plan

* Database Decision

The system will use PostgreSQL as its relational database management system as 
PostgreSQL is suitable for this project because the system will manage structured and 
related information, including patients, appointments, departments, and queue records.

    A relational database will help maintain relationships between these records and 
  ensure that appointment information remains consistent.

* Hosting Plan


The system will be hosted using cloud-based services. below will be the arrangements 
and how it will be hosted:


   To host the PostgreSQL, i first sign up on a cloud host like Render in the same 
   region as my Backend, then i connect them together using a database connection link(DAtABASE_URL). then i create tables like paitients, appointment scheduling, queuing numbers.Then possibbly upgrade to a paid plan for automatic backups and enough storage.


## What to Buy and What to Build

* What to build

1. Appointment booking and cancellation.
2. Appointment availability management.
3. Patient queue management.
4. Patient dashboard.
5. Staff dashboard.
6. Queue status updates.

*  What We Will Buy           
- Vercel for Frontend hosting.
- Render for Backend hosting	.	
- PostreSQL for Database hosting.	
- JWT and bycrpt for security and authentication	
- Twillo oe email APIs for email update as well


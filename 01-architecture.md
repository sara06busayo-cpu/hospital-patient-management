## Hospital-Patient-Management

## Architectural Layers and Steps

For this project, I will be using the Three-Tier Architecture, which is divided into three main layers. Each layer has its own job, which makes the system easier to build, manage and maintain.

The three layers are:

* Presentation Layer (Frontend)

This is the part of the system that users interact with, It is where patients, doctors and administrators can have acces to the feature the web application offers.

Some of its functions include:

- Patients can create an account and log in.
- Patients can book appointments.
- Patients can cancel or reschedule appointments.
- Doctors can view their appointments.
- Administrators can manage users and monitor the system.

* Application Layer (Backend)

This layer handles the main operations of the system as it receives requests from the frontend, processes them and communicates with the database when necessary, either to retrieve or store information.

For example, when a paitent wants to books an appointment, the backend checks if the paitent is logged in, checks if the doctor is available at the selected time and then saves the appointment in the database.

* Data Layer (Database)

This layer is responsible for storing all the information used by the system.

Some of the information stored includes:

- Patients details.
- Doctor details.
- Appointment information.
- Doctor schedules and available time slots.
- User login details.
- Appointment history.

I will be using a relational database because the system contains different types of information that are connected to one another.

## Components Of The Backend

The backend is made up of different components in which each component handles a particular part of the system.

* Authentication and Authorization

This  handles users registration and login into the application and it makes sure that only registered users can access the system.

It also controls what each user is allowed to do. For example, paitents should not have access to the doctor's dashboard or the administrator's features or even other patients details.

* Users Management
This deals:
- Creating patient accounts.
- Managing doctor accounts.
- Updating user information.
- Managing administrator accounts.
- Activating and deactivating accounts.

* Appointment Management
This deals with:
- Booking appointments.
- Viewing booked appointments.
- Cancelling appointments.
- Rescheduling appointments.
- Updating appointment status.


* Doctor Scheduling
This component manages the doctors' working hours and availability.

It allows doctors to set the days and times they are available to see patients as well as prevent two patients from booking the same time slot.

For example, if a doctor is available from 9 AM to 2 PM and each appointment takes 30 minutes, the system can display the available time slots for paitents to choose from.

* Notification Management

This component is responsible for sending notifications and queuing updates to patients and doctors.

For example:

- A patient receives a notification after booking an appointment.
- A doctor is notified when a new appointment is booked.
- Patient receive notifications if an appointment is cancelled or rescheduled.
- A paitient is also notifird of their queuing number and live queuing updates.


* Admin Management

This component allows the administrator to manage and monitor the system, it is mostly handled by the receptionist or the front desk workers.

The administrator can:

-They add or remove doctors.
- Manage Patient accounts.
- View appointments.
- Monitor system activities.
- Manage user accounts.

* Database Management
This component handles how information is stored, retrieved and updated in the database.
 
- Patients - Stores patient information
- Doctors - Stores doctor information
- Admins - Stores administrator information
- Users - Stores login details and user roles
- Appointments - Stores appointment information
- Doctor Schedules - Stores doctors' working hours
- Notifications - Stores notification information

## Technology chosen And Why

The technologies i have chosen are easy to learn,they work well together and can handle the requirements needed for the system and their reasons why are:

* React.js: React.js will be used to build  interactive pages and it will also make it easier to build separate dashboards for patients, doctors and administrators.

* Node.js and Express.js : Node.js will be used to run the backend, while Express.js will help handle requests. I chose these technologies because they are easy to work with and to use with JavaScript, which is also used by React. 

* PostgreSQL: PostgreSQL will be used to store the information in the system. I chose PostgreSQL because it works well with related data. Since patients, doctors and appointments are connected, a relational database is a good choice.

* Prisma: Prisma will be used to connect the backend to the PostgreSQL database. Instead of writing complicated database queries every time, I can use Prisma to create, read, update and delete records.


* JWT and bcrypt: JWT (JSON Web Token) will be used to manage user authentication, while bcrypt will be used to hash passwords before storing them in the database .I chose these technoloies, because users information needs to be protected and Passwords should never be stored as plain text.

* Git and GitHub: Git and GitHub will be used to manage the project's source code. I chose them because they help keep track of changes made to the code. They also make it easier to go back to an earlier version if something goes wrong.


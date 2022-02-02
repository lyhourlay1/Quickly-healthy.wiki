# Documentation

_Suggested by Lyhour Lay, Lead Developer_

> I think it would be a great idea to make a health care application to help patients and doctors meet. My vision is to have a way for patients to be able to locate a provider fast near the San Francisco Bay Area. I'd like for them to be able to match their coverage with geolocation coordinates. 


## User Interaction
_Suggested by Grayson Poon, QuicklyHealthy Frontend Developer_

Will investigate looking into adding Google Maps. It will speed up a patient's core operation by having a visual reference of the location.


## Performance

_Suggested by Emmet Le, QuicklyHealthy Core Developer_

Investigating speeding up core operations by recognizing the core functionality of the application. This could be isolating logins as one route and covering geoqueries for another.


## Stability

_Suggested by Lyhour Lay, QuicklyHealthy Lead Developer_

The database should be able to accept change as we are being agile in our development. Patients have many concerns from healthy routines to medicated information. There are many bugs lurking in functional code. Therefore, running a large data bank of valid, invalid, or otherwise fuzzed inputs while recording and investigating errors and crashes should improve the robustness of our application.


## Coverage

_Suggested by Mauricio Lomeli, QuicklyHealthy Fullstack Developer_

The database can accept a lot of data formats, but there is room for one more. Images are widely downloaded from AWS but with recent events of AWS being down for days, the current database has enough storage to hold backups if AWS fails again. Its become a standard to make fail-safes for any references which have failed. 





# Quickly-healthy

## Background and Overview
Quickly Healthy is a minimal viable product that serves as a proof of concept for
application development, software engineering, and the user experience. These
challenges are expressed in the following ideals:

### Auth-feature: Signup/Login as patient

| Feature       | Patient                                                                       | Doctor                           |
|---------------|-------------------------------------------------------------------------------|----------------------------------|
| User          | Sign-in Sign-up update insurance                                              | sign-in sign-up verify doctor id |
| Health Record | View, upload, delete, update                                                  | Create, delete, view, and update |
| Map API       | Locate doctors that accept the insurance and currently accepting new patients | Create location when sign up     |
| Appointment Checkin | View todo list, medications, etc. | Create todo list and customize medication | 
| Chat | Like Slack | Like Slack |

## Functionality and MVP

- [ ] User authorization with sign in and log out functions
- [ ] Create an account and make a patient profile
- [ ] Uploading, editing, and removing health records
- [ ] Interactive map to show location of nearby providers that accept user's insurance
- [ ] Add/edit/delete appointments
- [ ] In-app appointment check-in

### Bonus Features

- [ ] Daily journaling with timely spaced memories to reflect on progress over the course of weeks/months/years
- [ ] Interactive activity/progress monitoring with the user's dcotor(s)
- [ ] One-on-one chat feature between patient and doctor

## WireFrames

![alt text](https://github.com/lyhourlay1/Quickly-healthy/blob/main/assets/wireframes/splash.jpg?raw=true)
![alt text](https://github.com/lyhourlay1/Quickly-healthy/blob/main/assets/wireframes/home.jpg?raw=true)

## Technologies and Technical Challenges

Frontend Technologies: React/Node.js and Google Maps API

Technical Challenges with Google Maps API:

* Fetching a new list of doctors that have offices within the view of the map as the user pans through the map
* Pinning each of the doctor's offices on the map
* The user should be able to drag the map around and scroll through it, without affecting or scrolling through the side-list of doctors (and vice-versa)

Technical Challenges with React/Node.js:

* Reading data from MongoDB and organizing for display
* Setting up the appropriate actions when making appointments and checking-in, without having actual users behaving as doctors
* Implementing enough doctor seeds to give useful feedback and realistic circumstances when using the application

###Backend: Node, Express, MongoDB

* Using Express from Node.js as our workframe and MonogDB as our database.
* MongoDB provides a scalable which is great for a quick coding developnent stage.
* MongoDB uses non-relational database which allows the developers to retrieve the
  data easily.
* NoSQL database provides benefits to developers like availbility, simple,
  inexpensive to query, and flexible model.

###MAP API

* We will be using MAP API from google to include the location of doctors and to
  allow user to find the doctor by location.



## Group Members and Work Breakdown
### Day 1
Emmett/Mauricio
* backend user auth/setup api

Lee/Grayson
* front end user auth

### Day 2
Emmett
* begin doctors(backend)

Lee
* implement appointments/check in (backend)

Grayson
* start splash page and connect map to the front end

Mauricio
* setup image upload(backend)
### Day 3
Emmett
* complete doctors/ begin appointment backend

Lee
* implement appointments/check in (frontend)

Grayson
* work on frontend map

Mauricio
* finish image uploads/ seed doctors
### Day 4
Emmett
* complete backend/test/debug

Lee
* complete appointment system

Grayson
* finish map on front end

Mauricio
* assist with remaining frontend/backend tasks
### Day 5
* update readMe, deploy to heroku

<img src="./images/login.gif" alt="login">


**Mentor**: Paulo Bocanegra
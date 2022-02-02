

## Documentation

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



# Background and Overview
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

- [X] User authorization with sign in and log out functions
- [X] Create an account and make a patient profile
- [X] Uploading, editing, and removing health records
- [X] Interactive map to show location of nearby providers that accept user's insurance
- [X] Add/edit/delete appointments
- [X] In-app appointment check-in


# WireFrames

<img width="500px" src="https://github.com/lyhourlay1/Quickly-healthy/blob/main/assets/wireframes/splash.jpg?raw=true" alt="wireframe" >
<br />
<img width="500px" src="https://github.com/lyhourlay1/Quickly-healthy/blob/main/assets/wireframes/home.jpg?raw=true" alt="home">
<br />

# Technologies and Technical Challenges

Frontend Technologies: React/Node.js and Google Maps API

### Technical Challenges with Google Maps API:

* Fetching a new list of doctors that have offices within the view of the map as the user pans through the map
* Pinning each of the doctor's offices on the map
* The user should be able to drag the map around and scroll through it, without affecting or scrolling through the side-list of doctors (and vice-versa)

### Technical Challenges with React/Node.js:

* Reading data from MongoDB and organizing for display
* Setting up the appropriate actions when making appointments and checking-in, without having actual users behaving as doctors
* Implementing enough doctor seeds to give useful feedback and realistic circumstances when using the application

### Backend: Node, Express, MongoDB

* Using Express from Node.js as our workframe and MonogDB as our database.
* MongoDB provides a scalable which is great for a quick coding developnent stage.
* MongoDB uses non-relational database which allows the developers to retrieve the
  data easily.
* NoSQL database provides benefits to developers like availbility, simple,
  inexpensive to query, and flexible model.

### Map API

* We will be using MAP API from google to include the location of doctors and to
  allow user to find the doctor by location.

<table>
  <tr>
      <td id="charis" align="center">
         <a href="https://github.com/Eruanne2">
         <img src="./images/easter-egg-profile.gif" width="100px;" alt=""/><br />
         <sub><b>Charis Ginn</b></sub></a>
      </td>
      <td id="paulo" align="center">
         <a href="https://www.linkedin.com/in/paulo-bocanegra">
         <img src="https://secure.gravatar.com/avatar/c90a96bff8b9b6d8b373f26e17851899?secure=true&size=300" width="100px;" alt=""/><br />
         <sub><b>Paulo Bocanegra</b></sub></a>
      </td>
      <td id="diego" align="center">
         <a href="https://www.linkedin.com/in/diego-chavez-784310114">
         <img src="https://secure.gravatar.com/avatar/883d91e6e71801506f51b55fcd83bc80?secure=true&size=300" width="100px;" alt=""/><br />
         <sub><b>Diego Chavez</b></sub></a>
      </td>
      <td id="jack" align="center">
         <a href="https://www.linkedin.com/in/jack-egbert">
         <img src="https://secure.gravatar.com/avatar/40f4a9d5284a0425bf1c0e0c0b3c4ab4?secure=true&size=300" width="100px;" alt=""/><br />
         <sub><b>Jack Egbert</b></sub></a>
      </td>
      <td id="mike" align="center">
         <a href="https://github.com/mwmadsen67">
         <img src="https://avatars.githubusercontent.com/u/45531900?v=4" width="100px;" alt=""/><br />
         <sub><b>Mike Madsen</b></sub></a><br />
      </td>
   </tr>
</table>
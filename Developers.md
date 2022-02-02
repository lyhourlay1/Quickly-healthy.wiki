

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
      <td id="lyhour" align="center">
         <a href="https://github.com/lyhourlay1">
         <img src="https://avatars.githubusercontent.com/u/61680337?v=4" width="100px;" alt=""/><br />
         <sub><b>Lyhour Lay</b></sub></a><br />
         <label>Lead Developer</label>
      </td>
      <td id="grayson" align="center">
         <a href="https://github.com/grayson-poon">
         <img src="https://avatars.githubusercontent.com/u/77777464?v=4" width="100px;" alt=""/><br />
         <sub><b>Grayson Poon</b></sub></a><br />
         <label>Frontend Developer</label>
      </td>
      <td id="emmet" align="center">
         <a href="https://github.com/emmetthe">
         <img src="https://avatars.githubusercontent.com/u/82421498?v=4" width="100px;" alt=""/><br />
         <sub><b>Emmet Le</b></sub></a><br />
         <label>Core Developer</label>
      </td>
      <td id="mauricio" align="center">
         <a href="https://www.linkedin.com/in/mauricio-l-759796172/">
         <img src="https://avatars.githubusercontent.com/u/46548793?v=4" width="100px;" alt=""/><br />
         <sub><b>Mauricio Lomeli</b></sub></a><br />
         <label>Full Stack</label>
      </td>
   </tr>
</table>
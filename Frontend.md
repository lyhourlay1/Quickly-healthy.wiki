# WireFrames

<img width="500px" src="https://github.com/lyhourlay1/Quickly-healthy/blob/main/assets/wireframes/splash.jpg?raw=true" alt="wireframe" >
<br />
<img width="500px" src="https://github.com/lyhourlay1/Quickly-healthy/blob/main/assets/wireframes/home.jpg?raw=true" alt="home">
<br />

Frontend Technologies: React/Node.js and Google Maps API

### Technical Challenges with Google Maps API:

* Fetching a new list of doctors that have offices within the view of the map as the user pans through the map
* Pinning each of the doctor's offices on the map
* The user should be able to drag the map around and scroll through it, without affecting or scrolling through the side-list of doctors (and vice-versa)

### Technical Challenges with React/Node.js:

* Reading data from MongoDB and organizing for display
* Setting up the appropriate actions when making appointments and checking-in, without having actual users behaving as doctors
* Implementing enough doctor seeds to give useful feedback and realistic circumstances when using the application


# Components

## Map
The Map component takes in a list of doctors and the current user. The doctors contain coordinates of their offices. 
The map omits providers which do not cover the current user's insurance. In this case the default user has ```UnitedHealthCare``` as their insurance.

```javascript
<Map doctors={doctors} currentUser={currentUser} />
```

<img width="400" src="https://github.com/lyhourlay1/Quickly-healthy/wiki/images/map.png" alt="map" ><br />
<img width="200" src="https://github.com/lyhourlay1/Quickly-healthy/wiki/images/providers.png" alt="map" ><br />


## Alerts

Alerts can be created at any component as they exist at the root level ready to begin notifying.
Alerts take in a type: String and a message: String. 

|Type| Context |
|---|---|
|'success'| A green colored alert signifying a successful action. |
|'error'| A red colored alert alerting the user of a system or user error. |

```javascript
createAlert: (type, message) => dispatch(createAlert(type, message))
```
<img src="https://github.com/lyhourlay1/Quickly-healthy/wiki/images/alert.png" alt="alert" ><br />


## Calendar
The ```AppointmentFormContainer``` creates the calendar view for selecting an appointment date. It takes in a doctor's id
and the current user. The component uses the ```Date``` standard built-in object to assemble a calendar grid.
The doctor id is used to fetch the doctor's availability matching with the current user.

```javascript
<AppointmentFormContainer doctorId={123} currentUser={currentUser} />
```

<img width="400" src="https://github.com/lyhourlay1/Quickly-healthy/wiki/images/calendar.png" alt="calendar" ><br />


## Login
A login is redirected to the home page if a user is logged in. Otherwise, access to the index
page is allowed but all other redirects will return a user back to the login page. To continue
forward with the application, the user must have an account registered.

```javascript
const Auth = ({ component: Component, path, loggedIn, exact }) => (
    <Route path={path} exact={exact} render={(props) =>
            !loggedIn ? (
                <Component {...props} />
            ) : (
                <Redirect to="/home" />
            )
        }
    />
);

<AuthRoute exact path="/login" component={LoginFormContainer}/>
```

<img width="250" src="https://github.com/lyhourlay1/Quickly-healthy/wiki/images/login.png" alt="login" ><br />

## Modal
The component for updating/editing, deleting, or checking in pops up as a modal. It's the top most widget on the screen
when activated.

```javascript
switch (modal.modalType) {
    case "appointmentDetails":
        document.body.style.overflow = "hidden";
        return <AppointmentDetails
            appointment={modal.entity.appointment}
            currentUser={modal.entity.currentUser} />;
    case "updateProfile":
        document.body.style.overflow = "hidden";
        return <UpdateProfileFormContainer />;
    case "checkIn":
        document.body.style.overflow = "hidden";
        return <CheckInContainer appointment={modal.entity.appointment} />;
    default:
        document.body.style.overflow = "scroll";
        return null;
}
```

<img width="300" src="https://github.com/lyhourlay1/Quickly-healthy/wiki/images/popup.png" alt="popup" ><br />




<br />
<br />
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
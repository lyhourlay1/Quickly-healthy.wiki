### Backend: Node, Express, MongoDB

* Using Express from Node.js as our workframe and MonogDB as our database.
* MongoDB provides a scalable which is great for a quick coding developnent stage.
* MongoDB uses non-relational database which allows the developers to retrieve the
  data easily.
* NoSQL database provides benefits to developers like availbility, simple,
  inexpensive to query, and flexible model.


### `session`
- ```POST /api/session``` - Login.
- ```DELETE /api/session``` - Logout.


### `users`
- ```GET /api/users/:user_id``` - Fetches a user's information.
- ```POST /api/users``` - Sign up.
- ```PATCH /api/users/:user_id``` - Updates a user's information.
- ```POST /api/users/:id/files``` - Adds a file for a user.

### `appointments`
- ```GET /api/appointments``` - Fetches the appointments index.
- ```GET /api/appointments/user/:user_id``` - Fetches all appointments by user_id.
- ```POST /api/appointments/user/:user_id``` - Creates a new appointment for user_id.
- ```PATCH /api/appointments/user/:user_id``` - Updates an appointment's information.
- ```DELETE /api/appointments/:id``` - Removes an appointment.

### `doctors`
- ```GET /api/doctors/:id``` - Fetches the doctor by id.
- ```POST /api/doctors/:doctor_id``` - Creates a doctor.
- ```PATCH /api/doctors/:doctor_id``` - Updates a doctor's data.
- ```DELETE /api/doctors/:doctor_id``` - Deletes a doctor from the database having doctor_id.
- ```POST /api/doctors/:id/files``` - Adds a file for a doctor.

### `records`
- ```GET /api/records/user/:user_id``` - Gets all records by user_id.
- ```POST /api/records/user/:user_id``` - Adds a record to the user.
- ```PATCH /api/records/user/:user_id``` - Updates a record of the user.
- ```DELETE /api/records/user/:user_id``` - Removes a record from the user.

### `images`
- ```GET /api/doctors/:id/image``` - Fetches the doctor's profile image by doctor_id.
- ```POST /api/doctor/:id/image``` - Adds the profile image for a doctor.
- ```GET /api/users/:id/image``` - Gets the user's profile image by user_id.
- ```POST /api/users/:id/image``` - Adds the profile image for a user.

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
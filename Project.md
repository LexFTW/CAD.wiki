# Project Details
In this document we will show the details of how we have worked, the issues we have dealt with and the restructuring.

---

## Flowchart
<p align="center">
  <img src="https://github.com/LexFTW/CAD/blob/master/assets/images/despliegue.jpg" />
</p>

> The App is used to connect to the NFC device with Firestore Cloud.
> The App scans the device and sends the data to the Firestore Cloud at the same time that it shows them in it.

---

## Goals
- [x] Multilanguage Module
> Get the application to support different languages, depending on the language the user has indicated on their operating system.
- Available languages:
  - es_ES
  - en_US
  - pt_PT

- [x] Login with *Email/Password* Module
> In this module the application will allow create account with email and password.

- [ ] Login with Google Account (Cancelled)
> In this module the application will allow sign in with Gmail Account.

- [ ] NFC Reader Module.
> This module will get the information about the glucose from the glucometer.

- [ ] Module about the Information about the Pacient.
> It will have the functionality of generating reports on how the patient manages his diabetes. So it will allow you to send information or to be able to correct errors more accurately and easily.

---

## Sprint 1

### Specifications
In this sprint we maked the next funcionalities:

* Project Structure.
* Installation of necesary libraries.
* Authentication configure with Firebase.
* Multilanguage configure.
* Screens:
  - Login Screen
  - Home Screen
  - Reader Screen
  - *Navigation Menu*
  
### Wireframes 
<p align="center">
  <img src="https://github.com/LexFTW/CAD/blob/develop/assets/images/Wireframes.png" />
</p>

### Incidences
During Sprint 1, we had certain incidents that have caused us to have to look for other ways and restructure
certain aspects of the application so that it does not in any way affect to a large extent the objectives set:

* Google has not compatibility with Expo CLI and not permit do login with a Gmail user. We decide replace Google Login for Facebook Login


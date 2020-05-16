### What kind of languages we are use?
In this project, we thought that a language that brought us something different from what we saw during our AMS course and that was better suited for our work was React Native next to the Expo framework.

### Why React Native?
React Native is a language created by Facebook in 2015. This language allow us programming in JavaScript native and create applications mobile for Android and iOS. So, why we used React Native and not Java? How we said before, React Native allow us create an application for Android and iOS, but another advantage against Java is that it processes information much faster than an application made with it. Also exists anothers disadvantage against Java, but also is true that we wanted to contribute something different.

Also, we thought about using Angular, but the learning curve was a little more difficult compared to React, and it’s not that fast.

### Who is Expo Framework?
Expo is a framework that allow us a create an application web using React Native, also he has another libraries to facilitate some tasks.

This converts the React Native code into ReactJS and in this way, having a Web Application identifies the content of the mobile application.

And finally, React Nativo can work with Expo SDK and we can develop the app and emulate it at the same time in a real mobile without having to emulate it with Android Studio or other alternatives, which gives much more comfort to test our components and faster.

As a matter of fact, Expo allows you to mount the application and publish it in the App Store and Play Store, in our case we will not do so because we consider that it is not yet a large enough application to be used by other users.

### What about Jest?
Jest is a framework that allows us to test our application components. We use it to be able to mock the entire part related to NFC data collection and save from it.

For those who do not know the concept of Mocking an application, mocking serves the following points:

- It allows us to simulate certain aspects of the application with false data, for example, to access a remote resource and obtain information from it.
- It allows us to prepare and establish all the criteria at the business level of the application so that, when we have access to those resources, the implementation is much faster and more secure.

Mocking the application for the above mentioned case has been very useful to us, since due to the inconvenience about the COVID-19 we could not have access to anything that could prove that our application supports NFC readings.

### What about Firebase?
Firebase is a platform created by Google, whose main function is to develop and facilitate the creation of quality apps with the tools it offers. Tools such as analytics, authentication, databases...

In this project we have not entered into all the possibilities offered by Firebase, in certain cases because we were not interested or did not have time to make good use of them, below we will comment on those that if we have used:

- Authentication: It allows us to manage all types of authentication and synchronize them with Firebase, from registering with a user with e-mail and password, to accounts already registered with Google Account or Facebook, even to do so by means of a fingerprint reader on mobile phones with this option.

In our case, the main idea was that our application would work with user registration by e-mail and password and Google Account, but because of a compatibility problem and we did not find the solution, we changed it for authentication with Facebook.

- Firestore Cloud: Firestore Cloud uses a Nosql structure, very similar to the one studied as Mongodb. Firestore also offers us the use of Realtime Database, so all data is synchronized on mobile devices.

- Cloud Functions: This tool is one of the most useful tools offered by Firebase, this tool allows to execute backend code in response to events that are activated by HTTPS requests. This tool can be very useful for the topic of updates, this is used a lot in mobile applications, as Whatsapp when creating backups of our conversations, but for a while, we could not find a utility and could not implement it.


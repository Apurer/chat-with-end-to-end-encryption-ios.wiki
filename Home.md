Welcome to the chat-with-end-to-end-encryption-ios wiki!

Open source chat app with minimal amount of user data stored on server side

Components of the chat app.
* HTTP server for validating Apple Sign In authentication
* TLS server for establishing connection between chat back-end and user
  * Crucial for sending encrypted messages and pub keys of users between each other
  * In case of one of the users not being online message is stored on server then pushed to the user it was intended to be sent / send immediately via FCM Data message
    * Need to investigate if temporally storing messages will be required in case of FCM connection problem / Give user ability to chose options on how his messages should be handled on the back-end
iOS Mobile app to start with 
    * User interface created using SwiftUI 
  Most of the user data stored on user device
  * Ability to monitor back-end server and to opt-out of functionality user doesn't want e.g.
    * Send messages via FCM Data message and send them only using Apps back-end - this will be default when both of the user are going to be online and app will be open
    * Temporally store encrypted messsages on Apps back-end when target user if offline and it's not possible to deliver message
## Technology Stack

### User Interface (UI)  - Android Studio Tool kit 

User Interface (UI) of an app is everything that the user can see and interact with. Android Studio provides a complete IDE which is designed specifically for Android development, including an advanced code editor and app templates. It also contains tools for development, debugging, testing, and performance that make it faster and easier to develop apps with preconfigured emulators. Here we have chosen **Java** as the programming language.

### Data Base Management System (DBMS) – Sqlite 

Here we have chosen a standalone DBMS  For this android app we don’t need much storage because only one user is going to use this and limited data is going to be stored So it can keep a local database instead of connecting to a external database or a server. Android comes in with built in Sqlite database implementation.

### Abstract Layer over Sqlite - Room

Room library is built on top of sqlite open helper class and it has 3 components 
* @Entity which represents tables within database 
*  @Dao (Data Access Object) where we write our queries 
*  @Database which contains database holder and servers as the main access point.

It provides Compile time verification of sql queries.It is convienient and better to use Room instead of using Sqlite APIs directly.

### Tool for Pre-populated local database – DB Browser for Sqlite

For this project mainly, we need 5 nos. pre-populated databases for standard weight, height considering gender base and one for vaccinations. For creating them we can use this tool DB Browser for Sqlite and it allows us to create databases conveniently without writing sql queries by ourselves.
Using this we can implemented pre-populated database without connecting to any server. Instead we have import that that database as an asset to android studio


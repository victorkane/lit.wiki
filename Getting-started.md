##Intro

For the very initial [[As a writer i can work on my texts]] we wanted simple user actor text object CRUD functionality with content shunted to a simple auth protected /textstream, as dealt with in [User Story issue #7](/victorkane/lit/issues/7).

##Screens
![lit screens](https://lh4.googleusercontent.com/-12gaTPmfxAM/Thmf-Q1Z6sI/AAAAAAAAAXk/wpQqYYEQ3PA/2011-07-10%25252009.47.56.jpg)

An outline of the screens:

* /  (login/join/splash)
  * /textview (on successful login)
    * /text/:id
      * /text/:id/edit
      * /user/:id
        * /user/:id/edit
        * /text/:id/edit
        * /text/new
  * /join

##Analysis & Design

* biz objects
  * user
    * session (express example)
  * text
  * textview (list of texts)

## Architecture
In this initial implementation we thought to base ourselves on 3 express examples, just as a first KISS
  
* auth
  * session
* route-separation

But the **express blog example** is much better!!! So we move onto that!

![lit arch](https://lh5.googleusercontent.com/-IRA7wKwd0kE/ThrY3EeSXOI/AAAAAAAAAXs/9G3Fa46cWpk/s800/2011-07-11%25252008.03.42.jpg)

##Implementation
**See commits for incremental implementation**
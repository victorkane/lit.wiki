##Intro

For the very initial [[As a writer i can work on my texts]] we wanted simple user actor text object CRUD functionality with content shunted to a simple auth protected /textstream, as dealt with in [User Story issue #7](/victorkane/lit/issues/7).

![lit screens](https://lh4.googleusercontent.com/-12gaTPmfxAM/Thmf-Q1Z6sI/AAAAAAAAAXk/wpQqYYEQ3PA/2011-07-10%25252009.47.56.jpg)

To set up simple CRUD of texts and /textstream, we need to follow this plan:

* biz objects
  * user
    * session (express example)
  * text
* nav stubs
  * home page /
  * /user
  * /textstream

In this initial implementation we based ourselves on 3 express examples, just as a first KISS
  
* auth
  * session
* route-separation


## Card
As a writer I can register as a user and work on my account and profile.

## Conversation
Go to [Implementation issue](/victorkane/lit/issues/6)

### Banner
The home page banner alternates between several tag based options: 

* Flash Fiction Slam-Dance
  * _A cloud app arena based on lit.js in which flash fiction authors slam-dance to fame, pushed onto the dance floor by their followers, who also feed them tid-bits to work on._
* Theory
* Haiku 
* ..

Flash fiction reference:

* http://en.wikipedia.org/wiki/Flash_fiction
* http://flashfictionblog.blogspot.com/ 

### Registration
See [[CouchDB based authentication for Express]] and [[Auth]]

**Conclusion**: [Use connect-couchdb](https://github.com/ryankirkman/connect-couchdb) in connection with express examples like auth and sessions, but using connect-couchdb instead of connect memory or connect-redis.

See [this page](http://mashable.com/2011/06/09/user-registration-design/#view_as_one_page-gallery_box1461)
 for examples of beautiful, modern, minimalist registration pages.

We can actually do convore one better, by putting the email as the first field and automatically populating the name field with the email name (in name@domain) which, although editable, will save many people time.

If Will opts to be included in the users directory, fields marked public will appear listed there. His up and down votes (if public) and (published) texts and public activities will appear in the home page activity stream. 

## Confirmation
Will arrives at the site because a friend invited him and there is nothing more than a minimalist login/registration page inviting him to join the community. He fills in his email and a password (once, no confirmation, since it can be resent to his mail any time once it has been confirmed).

Confirmation from the email takes Will to his profile page, where he can click to edit the various fields, and mark which information and activities should be made public should he opt to be included in the users directory and home page activity stream.

                                                                Return to [[User Stories]]
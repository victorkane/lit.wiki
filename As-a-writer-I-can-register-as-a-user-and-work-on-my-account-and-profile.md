## Card
As a writer I can register as a user and work on my account and profile.

## Conversation
Go to [Implementation issue](/victorkane/lit/issues/6)

### Plan
1. Create the CouchDB database with username, email, password design document.
2. Create the user model. Test.
3. Hook up to user route mapping: login, access to texts.
4. Hook up to user route mapping: registration.
5. Re-design user database and model to include profile fields (simple: First name, Last name, City, Country).
5. Hook up to user route mapping: edit profile.

### Implementation notes

#### 1. Create the CouchDB database with username, email, password design document.

Creating the "CouchDB database" actually means to simply create the db, but to also version the design document, which contains all the views. Maybe there should be an admin function to view the current CouchDB design document.

Then, add a basic view so we can then query by keys and get expected results.

````javascript
{
   "_id": "_design/default",
   "_rev": "1-1e0cdf5a80f0814e6d88ffd576fa7f42",
   "language": "javascript",
   "views": {
       "login": {
           "map": "function(doc) {
             emit(doc.registration_email, doc);
           }"
       }
   }
}
````
Command-line test:

````
$ curl -X GET 'http://localhost:5984/lit-users/_design/default/_view/login?key="vk@hotmail.com"'
{"total_rows":2,"offset":1,"rows":[
{"id":"0cfa9dd585e0a275554c02e027001e2b","key":"vk@hotmail.com","value":{"_id":"0cfa9dd585e0a275554c02e027001e2b","_rev":"2-f6492f83eee3134eebacff74df2e6d4a","registration_email":"vk@hotmail.com","first_name":"Victor","last_name
":"Kane","password":"1234"}}
]}
````

#### 2. Create the user model. Test.

Tested via console.log statements.

#### 3. Hook up to user route mapping: login, access to texts.

Done for: [9a6ce52](https://github.com/victorkane/lit/commit/9a6ce527a924f12a59da12825527824184b34528)

#### 4. Hook up to user route mapping: **registration**.

Done for [6e7d976](/victorkane/lit/commit/6e7d9761a4bc1cb807c293731afcf0b3187ebcd9)
** Work in progress **

* Place link to registration (/register) on GET login page.
* Implement registration form.
* Implement user route for POST of the registration form.
* Implement user model save method
* Test!

#### 5. Re-design user database and model to include profile fields (simple: First name, Last name, City, Country).
[postpone: too easy, also dependent on what we actually need later on]
#### 6. Hook up to user route mapping: **edit profile**.


#### prior conversations
**20 Jul 2011** Let's get the user CRUD going based on CouchDB, when ready hook into authentication (user.js) 

See http://awebfactory.com.ar/node/467#couchdb and http://library.linode.com/databases/couchdb/ssh-tunnel for setting up the secure tunnel to manage your CouchDB instance from your desktop/laptop.

* Run the perl script
  * `$ ./couchdb-tunnel.pl start`
* Go to http://localhost:5984/_utils/

Working with the CouchDB user database from the command line:

* `$ curl http://127.0.0.1:5984/`
  * `{"couchdb":"Welcome","version":"1.0.2"}`
* `$ curl -X {method} http://127.0.0.1:5984/`
  * This replaces the default `GET` method with the specified method
* Create the lit_user database
  * `$ curl -X PUT http://127.0.0.1:5984/lit_user`
    * `{"ok":true}`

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

**Latest conclusion**: Using something simpler based on user module based on express auth example; can be connected to a user model with couchdb persistence.
**First Conclusion**: [Use connect-couchdb](https://github.com/ryankirkman/connect-couchdb) in connection with express examples like auth and sessions, but using connect-couchdb instead of connect memory or connect-redis.

See [this page](http://mashable.com/2011/06/09/user-registration-design/#view_as_one_page-gallery_box1461)
 for examples of beautiful, modern, minimalist registration pages.

We can actually do convore one better, by putting the email as the first field and automatically populating the name field with the email name (in name@domain) which, although editable, will save many people time.

If Will opts to be included in the users directory, fields marked public will appear listed there. His up and down votes (if public) and (published) texts and public activities will appear in the home page activity stream. 

## Confirmation
Will arrives at the site because a friend invited him and there is nothing more than a minimalist login/registration page inviting him to join the community. He fills in his email and a password (once, no confirmation, since it can be resent to his mail any time once it has been confirmed).

Confirmation from the email takes Will to his profile page, where he can click to edit the various fields, and mark which information and activities should be made public should he opt to be included in the users directory and home page activity stream.

                                                                Return to [[User Stories]]
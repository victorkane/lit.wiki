## Card
As a writer i can work on my texts from my profile page once I am a registered user and logged in after having verified email address.

## Conversation
Go to [Implementation issue #7](/victorkane/lit/issues/7)

### Current work

#### Re-opened this user story in order to fully implement it. 

<s>We need to completely refactor the text model along the clean lines of the user model, and persist texts by author in Couchdb.</s>

Actually it's the other way around, the fake data store Text prototype is much cleaner than User.

* [done] Created database `lit_texts` (should I just have had a single database for this application?)
* [done] Edited text model to implement save
* Implement `/textview` with a view by author
* Implement `/text/:text with view 
* Implement `/text/:text/edit

`/textview` up till now requires getCount() and getTexts. Count could be the following:

````
 "count": {
           "map": "function(doc) {\n  emit(doc.author, 1);\n}",
           "reduce": "_count"
       }
````

So we can query the views by key in the following design document:

````
{
   "_id": "_design/default",
   "_rev": "4-52ca664ce3ae66003cb8c74388d7c7db",
   "language": "javascript",
   "views": {
       "count": {
           "map": "function(doc) {\n  emit(doc.author, 1);\n}",
           "reduce": "_count"
       },
       "byAuthor": {
           "map": "function(doc) {\n  emit(doc.author, doc);\n}"
       }
   }
}
```` 

#### Then we can go back and finish #6 with full navigation as per [Getting started](/victorkane/lit/wiki/Getting-started).

### Initial implementation
We are doing an initial version of this in the first sprint as the first user story to implement just to get the ball rolling on the texts since I need something going on in order to implement [[As a writer I can register as a user and work on my account and profile]].

Similar to a blog, we have simple CRUD of texts, and all texts promoted to a /textstream route. The / home page is a simple splash screen and logon followed by a list of public texts. When you are registered and go "home" you actually go to the /textstream route, which is a list of public + reg user shared texts. Progress, implementation details at [Implementation issue](/victorkane/lit/issues/7). Sitemap at [[Getting started]].

* Now working on: primary menu
  * menu partial called with menu array passed down in each route rendering 
* Next up: user profiles
* Next up: auth based on auth express example

## Confirmation
Will registers on the site and fills out some of his profile info, then logs out. 

He soon logs in again, but although he gains access to his profile page, he finds he cannot edit it. There is a message telling Will to verify his email by clicking on the link sent to the email he specified upon registering, or by entering the registration code found in that mail into a temporary field appearing next to the message.

Will accesses his mail and copies the registration code, then pastes that into the temporary field. Upon success, he finds his profile editable again (alternatively he could have clicked on the link sent to him in his registration email).

There is a link on his profile page when he is logged in, saying "You haven't entered any texts yet. Click here to create your first text."

Will clicks on the link and creates his first text, much as he would a blog post. There is a title, a textarea for the text itself, as well as a tagging system to create and apply tags (i.e. flash fiction, micro-story, haiku, poem) to the text.

Will enters a title and text body (title is optional, if empty it is taken from the first so many characters of the text body field) and clicks on the Save button. He then sees the text listed on his profile page when he is logged in, in a table with his other texts. There are columns containing action items like Edit, Publish, Delete, and share.

Will clicks on Publish, then notices the text is published on the front page activity stream even though he is logged out.

                                                                Return to [[User Stories]]
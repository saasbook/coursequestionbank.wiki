* Questions with images should render properly in preview mode
* Small checkboxes rather than big button labels for "add to collection"
* Make all public collections instructor-shared (migration)
* Change status of collection to Instructors or Public: if contains questions that wouldn't be visible to students, warn which ones before doing so
* Search public collections by name of collection or by creator
* Add new RuQL element: static text (either plain or can include HTML with `:raw => true`)
* Simple API: get specific question in particular format, get collection (returns list of question ids) in particular format
  * (later: post question results)
* Export "EdXML" (now OLX) directly *into* an edX course, via either API integration or scraping
* Allow import in the much simpler ASCII format that edX uses for mult-choice questions
* Allow import/export of [QTI](https://en.wikipedia.org/wiki/QTI)

# Already Done (waiting to be integrated with main repo)
* Reconcile diffs between current Ruql gem and the one in the app, issue PR for gem update. All future changes to Ruql should be to gem repo
* Collections can be private, public, or instructors only.  (instructor can see other "instructor" collections, but not "private"; students can see only "public")
* Allow public student login

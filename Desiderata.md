* Questions with images should render properly in preview mode
* Small checkboxes rather than big button labels for "add to collection"
* When importing/exporting questions, order of answer choices should be preserved (it's currently not)
* When importing/exporting questions, if the question as a whole has an explanation but the individual answers do not, the explanation should *not* be repeated as an option of each answer when exported to RuQL format
* Make all public collections instructor-shared (migration)
* Change status of collection to Instructors or Public: if contains questions that wouldn't be visible to students, warn which ones before doing so
* Search public collections by name of collection or by creator
* Add new RuQL element: group
```ruby
group "Quiz part 3" do
  image "optional image URL, if a figure goes with group"
  description "The following questions refer to the figure above."
  choice_answer do... end
  fill_in do...end
  description "Here is some additional descriptive text in the middle of the questions."
  choice_answer do ...end
  # etc
end
```
  * HTML renderer should place the group in a `<div>` with a well-known class, for styling purposes
  * Each `description` should also be in a `<div>` with well-known clas
  * question numbering should not restart across new group boundary
* Ensure each answer to a question has consistent answer ID, and then...
* Be able to record student responses to questions as `(student id, question id, answer id, timestamp)` tuple
* Simple API: get specific question (by uid) in particular format, get collection (returns list of question ids) in particular format
  * (later: post question results)
* Export "EdXML" (now OLX) directly *into* an edX course, via either API integration or scraping
* Allow import in the much simpler ASCII format that edX uses for mult-choice questions
* Allow import/export of [QTI](https://en.wikipedia.org/wiki/QTI)

# Already Done (waiting to be integrated with main repo)
* Reconcile diffs between current Ruql gem and the one in the app, issue PR for gem update. All future changes to Ruql should be to gem repo
* Collections can be private, public, or instructors only.  (instructor can see other "instructor" collections, but not "private"; students can see only "public")
* Allow public student login

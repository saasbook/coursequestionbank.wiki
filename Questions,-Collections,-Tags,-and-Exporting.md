# Question Types and Attributes

RuQL (and therefore Question Bank) support five types of
short-answer questions: select answer from a dropdown menu, fill in the
blank, multiple choice (single answer), multiple choice (select all that
apply), and true/false.

Each question also has the following attributes:

* globally-unique UID, creation date, identity of the creator
* Bloom category (in the simplified-Bloom taxonomy): Remember, Understand, Apply, Evaluate (optional)
* Private flag (private questions can be seen only by their creator; public questions can be seen by anyone)

# Questions with accompanying images

RuQL has weak support for a single image per question. (So, e.g., if a question has answer choices that are images, at least for now you have to create a single image showing all the choices, and associate the image with the question.)

You can import questions with images using the `:image => `_url_ attribute in RuQL, but **the URL must be canonicalized and absolute**, so you must host the images on one of the many free image-hosting sites such as [imgur].

# Searching

The left-hand vertical navbar lets you search for questions using a variety of filters:

* Keywords: searches the full text of the question (including its answer choices) for one or more words
* Tags: find questions tagged with *all* the given tags
* Filter by problem type (if none checked, all types OK)
* Filter by Bloom category (if none checked, all Bloom categories OK)
* Collections (see below): if any collections are checked, limits search to questions in those collections

You can sort the results by relevance (relative to full-text search), date of question creation, or date of the last time the question was exported as part of a collection (see below).

At the bottom of the page are links that let you choose whether to view 5, 30, or 60 search results per page.

# Organizing Questions into Collections

You can create a Collection to hold a static set of questions, for
example, the questions you are including on a particular quiz or
homework.

To use this feature, click **My Collections** in the top (main) menu to view your collections or create a new one.  A Public collection is one that other users can see.  A Private collection is one that only you can see.

Whenever you do a search for questions, underneath each question that matched your search are buttons labeled with the names of your collections. Clicking one of these labels adds the question to that collection.

To remove questions from a collection or to delete the collection, go to **My Collections** and click on the collection's name.  (Neither of these actions deletes the underlying question.)

# Exporting

To export the contents of a collection in a variety of formats, go to **My Collections** and click on the collection's name, then the **Export** button in the top right corner.

# Tags

You can also add tags to questions.  Anyone can tag a public question, and the question accumulates the tags of anyone who tagged it.

To batch-tag several questions resulting from a search, check the checkbox to the left of each question (or use the "check all" box at the top of the search results), then enter one or more comma-separated tags next to **Tag checked problems** in the upper right corner, and finally click that button.

To tag a single question in a search result, enter one or more comma-separated tags in the **Add tags** text field to the right of the question text.


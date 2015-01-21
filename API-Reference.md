# API Reference

This is an API reference for Pepperminty Wiki. It details all the different kinds of requests that you can make, how you should make them, and what you can expect to get back.

The Pepperminty Wiki is based on the `action` GET parameter. The following headings detail each action that Pepperminty Wiki currently understands.

## view
This is the default action. If you don't specify an action, this action will be performed. Displays the content of a page.

Parameter | Method | Optional? | Default Value | Meaning
----------|--------|-----------|---------------|--------------------
page      | GET    | Yes       | (set in the settings) | The name of the page you want to view.
printable | GET    | Yes       | no            | Determines whether the output is 'printable'. May be set to either `yes` or `no`. `yes` causes Pepperminty Wiki to miss out the top navbar and add a special footer to the bottom of the page.

## edit
Presents you with a page that you can use to edit your wiki.

Parameter | Method | Optional? | Default Value | Meaning
----------|--------|-----------|---------------|--------------------
page      | GET    | Yes       | (set in the settings) | The name of the page you want to edit.
newpage   | GET    | Yes       | (not set)     | Whether a new page is being created. All this does is change the title of the page and blank the edit box.

## save
Saves the edits you made on the page outputted by the `edit` action.

Parameter | Method | Optional? | Default Value | Meaning
----------|--------|-----------|---------------|--------------------
page      | GET    | Yes       | (set in the settings) | The name of the page you want to save to.
content   | POST   | No        | n/a           | The new content of the page to save to disk.

## list
Lists all the page on your wiki.

(no parameters may be used with this action)

## delete
Deletes a page. You must be logged into an admin account in order to use this action.

Parameter | Method | Optional? | Default Value | Meaning
----------|--------|-----------|---------------|--------------------
page      | GET    | Yes       | (set in the settings) | The name of the page you want to delete to.
delete    | GET    | Yes       | n/a           | Set this to `yes` if you really want to delete a page. Otherwise, you get a confirmation page with a link that includes `delete=yes`.
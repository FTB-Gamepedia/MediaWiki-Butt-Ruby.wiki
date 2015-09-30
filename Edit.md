The sub-module of MediaWiki::Butt for changing wiki content. Its methods are included in [[MediaWiki::Butt]], so you can use these methods with your instance of MediaWiki::Butt.

## Methods
### edit
Performs a standard edit. When successful, returns the new revision ID. When unsuccessful, will return the error code (not the error info, please look at the API documentation for that). Proper errors for failed edits is planned.

It cannot create pages. That feature will come in future versions of the gem.

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Edit)

#### Arguments
* `title`: The page title
* `text`: The new content
* `summary`: The edit summary (optional)
* `minor`: Whether to mark it as minor, boolean, defaults to false.
* `bot`: Whether to mark it as bot, boolean, defaults to true.

#### Example
``` ruby
text = butt.get_text("Page")
text = text.gsub(/old lowercase content/, "NEW CAPITALIZED CONTENT")
id = butt.edit("Page", text, "capitalized content yo", true)
```
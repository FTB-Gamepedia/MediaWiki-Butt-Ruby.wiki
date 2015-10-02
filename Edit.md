The sub-module of MediaWiki::Butt for changing wiki content. Its methods are included in [[MediaWiki::Butt]], so you can use these methods with your instance of MediaWiki::Butt.

## Methods
### edit
Performs a standard edit. When successful, returns the new revision ID. When unsuccessful, will return the error code (not the error info, please look at the API documentation for that). Proper errors for failed edits is planned.

It cannot create pages. Please use create_page for that.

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

### create_page
Creates a new page. If successful, returns the page ID. If unsuccessful, returns the error code.

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Edit)

#### Arguments
* `title`: The new page's title.
* `text`: The new page's content.
* `summary`: The edit summary. Defaults to "New page".
* `bot`: Will mark the edit as a bot edit if true. Defaults to true, for your convenience, bot developers.

#### Example
``` ruby
text = "¡MediaWiki::Butt es el mejor gema! ¿Por qué yo usaría otras gemas? ¡No sé!"
butt.create_page("Mejor", text, "Creó nuevo pagina")
```

### upload
Uploads a file to the wiki by a URL. Returns true if successful, or if unsuccessful, a string containing the warning.

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Upload)

#### Arguments
* `url`: The URL to the file.
* `filename`: The preferred filename. This can include File: at the beginning, but it will be removed through regex. Optional. If ommitted, it will be everything after the last slash in the URL.

#### Example
``` ruby
url = "https://imgur.com/someimage.png"
butt.upload(url, "SomeImage.png")
```
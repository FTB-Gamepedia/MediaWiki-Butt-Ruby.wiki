The sub-module of MediaWiki::Butt for query property actions. Its methods are included in [[MediaWiki::Butt]], so you can use these methods with your instance of MediaWiki::Butt.

## Methods
### get_text
Gets the wiki text for the given page. Returns nil if it for some reason cannot get the text, for example, if the page does not exist. Returns a string.

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Revisions)
#### Arguments
* `title`: The page

#### Example
``` ruby
text = butt.get_text("User:Pendejo")
```
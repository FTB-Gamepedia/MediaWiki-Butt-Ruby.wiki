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

### get_id
Gets the ID number for the given page. Returns nil if it cannot get the ID.

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Revisions)

#### Arguments
* `title`: The page title

#### Example
``` ruby
id = butt.get_id("User:Pendejo")
```

### get_token
Gets the token for the given type. This method should rarely be used by normal users. If no user is logged in at the time, it will return "+\\".

See also: [API:Tokens](https://www.mediawiki.org/wiki/API:Tokens), [API:Info (what the gem actually uses)](https://www.mediawiki.org/wiki/API:Info)

#### Arguments
* `type`: The type of token.
* `title`: The page title for the token. Optional.

#### Example
No example provided as this method should basically never be used by normal users. See [[Edit]] for an example of this being used.
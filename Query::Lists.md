The sub-module of MediaWiki::Butt for query list actions. Its methods are included in [[MediaWiki::Butt]], so you can use these methods with your instance of MediaWiki::Butt.

## Methods
### get_category_members
Returns an array of all pagee titles that belong to a given category.

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Categorymembers)

#### Arguments
* `category`: The category title. It can include "Category:", or not, it doesn't really matter because we will add it if it is missing.
* `limit`: The maximum number of members to get. Defaults to 500, and cannot be greater than that unless the user is a bot. If the user is a bot, the limit cannot be greater than 5000.

#### Examples
    members = butt.get_category_members("Category:Butts", 5000)
    members.each do |butt|
      puts butt
    end

### what_links_here
Gets an array of backlinks to a given title.

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Backlinks)

#### Arguments
* `title`: The page to get the backlinks of.
* `limit`: The maximum number of pages to get. Defaults to 500, and cannot be greater than that unless the user is a bot. If the user is a bot, the limit cannot be greater than 5000.

#### Example
    backlinks = butt.what_links_here("Butt", 5000)
    backlinks.each do |buttlink|
      puts buttlink
    end

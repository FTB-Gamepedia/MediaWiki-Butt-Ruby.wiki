The sub-module of MediaWiki::Butt for query list actions. Its methods are included in [[MediaWiki::Butt]], so you can use these methods with your instance of MediaWiki::Butt.

## Methods
### get_category_members
Returns an array of all pagee titles that belong to a given category.

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Categorymembers)

#### Arguments
* `category`: The category title. It can include "Category:", or not, it doesn't really matter because we will add it if it is missing.
* `limit`: The maximum number of members to get. Defaults to 500, and cannot be greater than that unless the user is a bot. If the user is a bot, the limit cannot be greater than 5000.

#### Examples
``` ruby
members = butt.get_category_members("Category:Butts", 5000)
members.each do |butt|
  puts butt
end
```

### what_links_here
Gets an array of backlinks to a given title.

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Backlinks)

#### Arguments
* `title`: The page to get the backlinks of.
* `limit`: The maximum number of pages to get. Defaults to 500, and cannot be greater than that unless the user is a bot. If the user is a bot, the limit cannot be greater than 5000.

#### Example
``` ruby
backlinks = butt.what_links_here("Butt", 5000)
backlinks.each do |buttlink|
  puts buttlink
end
```

### get_random_pages
Returns an array of random pages.

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Lists)

#### Arguments
* `number_of_pages`: The number of articles to get. Defaults to 1, cannot be greater than 10 for users, and 20 for bots.
* `namespace`: The namespace ID number. Defaults to 0, or the main namespace.

#### Example
``` ruby
random_pages = get_random_pages(5, 1)
```
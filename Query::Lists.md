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

### get_usergroups
Gets an array of all the user's groups. Returns an array of all the user's groups, or false if the username argument is nil and Butt is not logged in as anyone.

See also: [Userinfo](https://mediawiki.org/wiki/API:Userinfo), [Users](https://www.mediawiki.org/wiki/API:Users)

#### Arguments
* `username`: The username to get groups of. Optional. Defaults to the currently logged in user.

#### Example
``` ruby
groups = butt.get_usergroups
if groups.include? "some group"
  return true
end
```

### get_contrib_count
Gets contribution count for the user. Returns false if username argument is nil and Butt is not logged in. An integer value of the contribution count if autoparse is false. A formatted string version of the contribution count if autoparse is true.


See also: [Userinfo](https://mediawiki.org/wiki/API:Userinfo), [Users](https://www.mediawiki.org/wiki/API:Users)

#### Arguments
* `username`: The username to get the contribution count of. Optional. Defaults to the currently logged in user.
* `autoparse`: Whether to automatically format the string with commas. Defaults to true.

#### Example
``` ruby
count = butt.get_contrib_count("Fuccboi")
puts "Vés a este fuccboi, él tiene #{count} contribuciones! Puto!"
```

### get_userrights
Gets an array of the user rights for the user. Returns false if `username` is nil and the Butt is not logged in.

See also: [Userinfo](https://mediawiki.org/wiki/API:Userinfo), [Users](https://www.mediawiki.org/wiki/API:Users)

#### Arguments
* `title`: The user to get the rights for. Optional. Defaults to the currently logged in user.

#### Example
``` ruby
rights = butt.get_userrights("TheOneWithAllTheRights")
puts "Look at all his rights!"
rights.each do |r|
  puts r
end
```

### get_registration_time
Gets a DateTime object of when the user registered. Returns false if `username` is nil and the Butt is not logged in.

See also: [Userinfo](https://mediawiki.org/wiki/API:Userinfo), [Users](https://www.mediawiki.org/wiki/API:Users)

#### Arguments
* `username`: The username to get the registration date and time of. Optional. Defaults to the currently logged in user.

#### Example
``` ruby
datetime = butt.get_registration_time
# do something with this object
```

### get_user_gender
Gets the gender for the provided user. Returns a string of "male", "female", or "unknown".

See also: See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Users)

#### Arguments
* `username`: The user.

#### Example
``` ruby
if butt.get_user_gender == "male"
  "Él es un hombre"
end
```

### get_search_result_amount
Gets the amount of results for the search value. Returns an int.

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Search)

#### Arguments
* `search_value`: The thing to search for.
* `namespace`: The namespace to search in. Defaults to the main namespace. If it is not a valid namespace, it will still use the main namespace.

#### Example
``` ruby
number_of_results = butt.get_search_result_amount("SatanicSanta")
results = butt.get_search_result_amount("SatanicSanta")
if number_of_results > 0
  results.each do |r|
    puts r
  end
end
```

### get_search_results
Gets an array containing page titles that matched the search.

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Search)

#### Arguments
See get_search_result_amount

#### Example
See get_search_result_amount

### get_userlists
Gets user information. This method should rarely be used by normal users. Returns the full parsed response if successful, or nil if the username argument is nil and the Butt is not logged in.

See also: [Userinfo](https://mediawiki.org/wiki/API:Userinfo), [Users](https://www.mediawiki.org/wiki/API:Users)

#### Arguments
* `prop`: The usprop parameter.
* `username`: The username to get info for. Optional. Defaults to the currently logged in user if ommitted.
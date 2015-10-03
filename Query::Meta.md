The sub-module of MediaWiki::Butt for query metainformation actions. Its methods are included in [[MediaWiki::Butt]], so you can use these methods with your instance of MediaWiki::Butt.

## Methods
### get_filerepo_names
Returns an array of all of the wiki's file repository names. 

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Filerepoinfo)

#### Arguments
This method has no arguments.

#### Example
``` ruby
names = butt.get_filerepo_names
names.each do |name|
  puts name
end
```

### get_current_user_meta
Gets meta information for the currently logged in user. Returns the full response, or false if not logged in. This is mostly used for compatibility with not setting the username argument in some query methods.

See also: [MediaWiki action documentation](https://mediawiki.org/wiki/API:Userinfo)

#### Arguments
* `prop`: The uiprop to get.

#### Example
This method shouldn't really be used for general use. 
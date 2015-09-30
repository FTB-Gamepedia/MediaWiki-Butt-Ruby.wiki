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

### get_usergroups
Gets the usergroups for the currently logged in user. If no user is logged in, it returns false.

See also: [MediaWiki action documentation](https://mediawiki.org/wiki/API:Userinfo)

#### Arguments
This method takes no arguments.

#### Example
``` ruby
groups = butt.get_usergroups
if groups.include? "some group"
  return true
end
```
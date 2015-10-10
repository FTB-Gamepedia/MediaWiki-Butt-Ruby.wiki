The sub-module of Meta for getting siteinfo meta data.

See also: [MediaWiki Documentation](https://www.mediawiki.org/wiki/API:Siteinfo)

## Methods
### get_siteinfo
Gets wiki information. This method should rarely be used by normal users.

#### Arguments
* `prop` (String) The siprop parameter.

#### Return
Returns a parsed full response.

#### Example
This method shouldn't be used by normal users.

### get_statistics
Gets the statistics for the wiki, such as article count, page count, admin count, user count, active user count, etc.

#### Arguments
This method takes no arguments.

#### Return
Returns a `Hash`.

#### Example
``` ruby
hash = $butt.get_statistics
```

### get_general
Gets the "general" information for the wiki.

#### Arguments
This method takes no arguments.

#### Return
Returns a `Hash`.

#### Example
``` ruby
hash = $butt.get_general
```

### get_extensions
Gets all the extensions that are installed.

#### Arguments
This method takes no arguments.

#### Return
Returns an `Array`.

#### Example
``` ruby
if $butt.get_extensions.include? 'OreDict'
  puts 'sup ftb wiki'
end
```

### get_languages
Gets all the languages on the wiki and their according codes.

#### Arguments
This method takes no arguments.

#### Return
Returns a `Hash`, formatted as `code => name`.

#### Example
``` ruby
hash = $butt.get_languages
```

### get_namespaces
Gets all the namespaces on the wiki, and their according IDs. This is different than the Namespaces module.

#### Arguments
This method takes no arguments.

#### Return
Returns a `Hash`, formatted as `ID => name`.

#### Example
``` ruby
hash = $butt.get_namespaces
```
MediaWiki::Butt is the main class in this Ruby Gem. It includes methods from [[Query::Lists]], [[Query::Properties]], [[Query::Meta]], and [[Auth]].

## Constructor
To work with any MediaWiki::Butt methods, you must first create an instance of it.

### Arguments
* `url`: The FULL wiki URL. api.php can be omitted, but it will make harsh assumptions about your wiki configuration.
* `use_ssl`: Whether or not to use SSL. Will default to true.

### Example
``` ruby
butt = MediaWiki::Butt.new("http://ftb.gamepedia.com")
```

## Methods
### is_user_bot?
Returns true if the given user is in the "bot" group. This can be helpful to some developers, but it is mostly for use internally in MediaWiki::Butt. Returns true if the user is a bot, false if they are not, and false if it cannot get a user.

#### Arguments
* `username`: The username to check. If omitted, will use the currently logged in user.

#### Example
``` ruby
butt.login("Username", "Password")
if is_user_bot?
  # do shit
end
```

### post
Performs a generic HTTP POST action and provides the response. This method generally should not be used by the user, unless there is not a method provided by the Butt developers for a particular action.

#### Arguments
* `params`: A basic hash containing MediaWiki API parameters. Please see [the MediaWiki API](https://mediawiki.org/wiki/API) for more information. Note that the 'format' parameter is not necessary, because it will always be 'json'.
* `autoparse`: Whether to provide a parsed version of the response's JSON, or the raw response. Will default to true.
* `header`: The header hash. Optional.

#### Examples
``` ruby
params = {
  action: 'login',
  lgname: 'username',
  lgpassword: 'password'
}
response = butt.post(params, true, { 'set-cookie' => 'cookie' })
```

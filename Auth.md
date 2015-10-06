The sub-module of MediaWiki::Butt for authentication actions. Its methods are included in [[MediaWiki::Butt]], so you can use these methods with your instance of MediaWiki::Butt.

## Methods
### check_create
Checks the create error and fails with the appropriate error. Does not return anything.

#### Arguments
* `error`: The parsed error code string.

#### Example
This method should not be used by normal users, only internally by the MediaWiki::Butt developers.

### check_login
Checks the login result for errors. Returns true if it is successful, else false with an error raised.

#### Arguments
* `result`: The parsed version of the result.
* `secondtry`: Whether this login is the first or second try. False for first, true for second.

#### Example
This method should not be used by normal users, only internally by the MediaWiki::Butt developers.

### create_account
Creates an account using the standard procedure.

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Account_creation)

#### Arguments
* `username`: The desired username.
* `password`: The desired password.
* `language`: The language code to be set as default for the account. Defaults to 'en', or English. Use the language code, not the name.
* `reason`: The reason for creating the account, as shown in the account creation log. Optional.

#### Example
``` ruby
butt.create_account("Username", "Password", "es", "EmailAddress@MailMain.com", "Quiero un nuevo acuenta sin embargo correocontraseña")
```

### create_account_email
Creates an account using the random password sent by email procedure.

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Account_creation)

#### Arguments
* `username`: The desired username.
* `email`: The email address.
* `reason`: The reason for creating the account, as shown in the account creation log. Optional.
* `language`: The language code to be set as default for the account. Defaults to 'en', or English. Use the language code, not the name.

#### Example
``` ruby
butt.create_account_email("MyUser", "MyEmailAddress@Whatever.com", "es", "Quiero una nueva acuenta porque quiero a comer caca")
```

### login
Logs the user into the wiki. This is generally required for editing and getting restricted data. Will return the result of #check_login

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Login)
#### Arguments
* `username`: The username
* `password`: The password

#### Example
``` ruby
butt.login("Username", "Password")
```

### logout
Logs the current user out. 

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Logout)

#### Arguments
No arguments.

#### Example
``` ruby
butt.logout
```

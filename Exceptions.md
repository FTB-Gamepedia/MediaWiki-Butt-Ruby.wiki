MediaWiki::Butt has a few custom errors/exceptions for when things go badly. They all inherit StandardError, because why not.

## AuthenticationError
These errors are raised during problems in [[Auth]].
### BlockedError
Raised when the user tries to log into a wiki that they are blocked on.

Error message: `User is blocked.`

### CreateBlockedError
Raised when MediaWiki tries to log you in, fails, and then tries to create an account for you, but your IP has been blocked from creating accounts.

Error message: `MediaWiki tried to automatically create an account for you, but your IP is blocked from account creation.`

### EmptyPassError
Raised when the `password` argument of `#login` is nil.

Error message: `You did not set the lgpassword paremeter.`

### IllegalUsernameError
Raised when the username that was provided via auth is illegal.

Error message: `You provided an illegal username.`

### NeedTokenMoreThanOnceError
This is the only AuthenticationError that is not directly copied from MediaWiki's API. This is a product of MediaWiki's double-auth system related to tokens and cookies. Basically, for whatever reason, it gave you the `NeedToken` result two times in a row.

Error message: `You tried to get the token more than once. You likely have some problem with your login call.`

### NoNameError
Raised when the `username` argument of `#login` is nil.

Error message: `You did not set the lgname parameter.`

### ThrottledError
Raised when the user logs in way too many times for the throttle.

Error message: `You've logged in too many times.`

### UsernameNotExistsError
Raised when the user tries to log into an account that doesn't exist.

Error message: `You provided a username that does not exist.`

### WrongPassError
Raised when the `password` argument of `#login` is incorrect.

Error message: `The password you provided is not correct.`

### WrongPluginPassError
Raised when the `password` argument of `#login` is incorrect according to an external plugin. If you know for a fact that the password is correct, you should consider submitting a bug report to whatever plugins your wiki has that mess with authentication.

Error message: `A plugin (not MediaWiki) claims your password is not correct.`
The sub-module of MediaWiki::Butt for methods relating to wiki administration. Its methods are included in [[MediaWiki::Butt]], so you can use them with your instance of MediaWiki::Butt.

## Methods
### block
Blocks the user.

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Block)

#### Arguments
* `user`: The user to block.
* `expiry`: The expiry timestamp using a relative expiry time. Defaults to 2 weeks.
* `reason`: The reason to show in the block log. Optional.
* `nocreate`: Whether to allow them to create an account. Defaults to true.

#### Example
``` ruby
$butt.block('Pendejo', '1 hour', 'He sucks', true)
```

### unblock
Unblocks the user.

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Block#Unblocking_users)

#### Arguments
* `user`: The user to unblock.
* `reason`: The reason to show in the block log. Optional.

#### Example
``` ruby
$butt.unblock('Pendejo', 'I guess he doesn\'t suck too bad.')
```
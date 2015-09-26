The sub-module of MediaWiki::Butt for query metainformation actions. Its methods are included in [[MediaWiki::Butt]], so you can use these methods with your instance of MediaWiki::Butt.

## Methods
### get_file_repo_names
Returns an array of all of the wiki's file repository names. 

See also: [MediaWiki action documentation](https://www.mediawiki.org/wiki/API:Filerepoinfo)

#### Arguments
This method has no arguments.

#### Example
    names = butt.get_filerepo_names
    names.each do |name|
      puts name
    end
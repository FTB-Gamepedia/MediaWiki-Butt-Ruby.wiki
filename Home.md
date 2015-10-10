Welcome to the MediaWiki::Butt Ruby Gem wiki! This is arguably the most informative source of documentation for the MediaWiki::Butt Gem, however, it is completely in-progress and incomplete.

Below is a basic list of method names. Documentation can be seen on their appropriate wiki page.
## List of methods
### Butt
* `initialize`
* `post`
* `user_bot?`

### Auth
* `check_login`
* `check_create`
* `login`
* `logout`
* `create_account`
* `create_account_email`

### Query
#### Meta
##### SiteInfo
* `get_siteinfo`
* `get_statistics`
* `get_general`
* `get_extensions`
* `get_languages`
* `get_namespaces`
* `get_namespace_aliases`
* `get_special_page_aliases`
* `get_magic_words`
* `get_all_usergroups`
* `get_allowed_file_extensions`
* `get_restrictions_data`
* `get_restriction_types`
* `get_restriction_levels`
* `get_skins`
* `get_extension_tags`
* `get_function_hooks`
* `get_variables`

##### FileRepoInfo
* `get_filerepoinfo`
* `get_filerepo_names`
* `get_filerepo_rooturls`
* `get_local_filerepos`
* `get_nonlocal_filerepos`
* `get_filerepo_urls`
* `get_filerepo_thumburls`
* `get_filerepo_favicons`

##### UserInfo
* `get_current_user_meta`
* `get_current_user_name`
* `current_user_hasmsg?`
* `get_changeable_groups`
* `get_realname`
* `get_email_address`
* `get_current_user_options`

#### Properties
* `get_text`
* `get_id`
* `get_token`
* `get_categories_in_page`

#### Lists
* `what_links_here`
* `get_category_members`
* `get_random_pages`
* `get_userlists`
* `get_usergroups`
* `get_userrights`
* `get_contrib_count`
* `get_registration_time`
* `get_user_gender`
* `get_search_result_amount`
* `get_search_results`

### Edit
* `edit`
* `create_page`
* `upload`
* `move`
* `delete`

### Administration
* `block`
* `unblock`
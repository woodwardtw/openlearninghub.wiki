The following shortcodes have been added to the theme to provide additional features related to the blog syndication.

## Syndicated Blogs
`[feedroll category="(name)|(id)" orderby="random|name|newest" count="10|X|all" authorlink="no|yes" blogslug="all-blogs"]`

Displays an ordered list of syndicated blogs for use in content and sidebars. 

* `category` can be the full name or database ID for a category; the default is the Syndicated category (everything subscribed)
* 'orderby' how the blogs are listed; 'random' (default); 'name' alpha order; 'newest' most recently added
* `count` how many to display; 'all' = all of them; default=10
* `authorlink` (default - "no") include a link to all syndicated post archive by the blog author
* `blogslug` default = "all-blogs" local page name that lists all blogs subscribed

### Examples

`[feedroll]` used in sidebar widget- lists 10 random blogs 

`[feedroll category="virginia" orderby="name" count="all"]` list all subscribed blogs associated with the Virginia Group category, listed in alphabetical order, likely used on a page

`[feedroll orderby="newest" count="all" authorlink="yes"]` list all subscribed blogs with links to author archives listed in order of most recently added first, likely used on a page



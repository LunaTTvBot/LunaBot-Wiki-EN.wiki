# User-Points Plugin

The User-Points Plugin allows you to give and take Points to/from Users, and save that amount persistent in the Database.  
This allows you to associate certain actions with a given Cost.

## How it works:

Every Users gains a certain amount of Points per Interval. 
Other Plugins may add or remove Points at their own whim.
Points is the generic term used within the Plugin, but the Owner can name them differently (Coins, Credits, ...).
To do this, the Owner sets `name_singular` and `name_plural` in the `PointSettings`.


These `Commands` are available to the Users:

### Check own Points

With this you can see how many points you currently have.

> `!{name_plural}`  

e.g.
> `!points`, `!credits`

### Give some Points to someone else

With this you can take some of your own points, and give them to someone else.
This will reduce your Points, and give them to the other User.

> `!transfer {user} {amount}`  

e.g.
> `!transfer CapCalamity 106`

### See a given Users Points

> Only available to Moderators / Owners

This shows you how many Points the given User has, if any.

> `!check {user}`  

e.g.
> `!check CapCalamity`

### Give a User free Points

> Only available to Moderators / Owners

This adds Points to the given User.
Does not reduce your own Balance.

> `!give {user} {amount}`  

e.g.
> `!give CapCalamity 53`

## Change List:

| Date           | Description    |
| -------------- | -------------- |
| __2016.06.28__ | First release  |
# Models

## `User`

**FIXME** - scrapped omnniauth (`provider`, `access_token`)

A `User` is the first kind of record created when visiting the app. This model represents the end-user, who logs into the app via Reddit.

Aside from timestamps (`created_at` and `updated_at`), the value of each attribute for a `User` record comes from using the omniauth-reddit gem. This gem provides a Reddit strategy for third-party logins, and is an extension of the omniauth gem.

- `uid` - a string of the user ID after authentication. In production, this will come from Reddit. In development, this will be the same value as `name`.
- `name` - the username returned from the method of authentication used. In production, this will be the user's Reddit username. In development, this will be whatever name the user entered for auth.
- `provider` - a string of the provider, or how the end-user logged into the app. The value will only ever be `"reddit"` in production, or `"developer"` in development.
- `access_token` - text returned after successful authentication. In production, this code is granted by Reddit. In development, this code is not yet used, so it will be set to `"developer"`.

## `SavedThing`

**FIXME** - considering whether to keep `payload`, or move to MTI

According to Reddit's API, `Thing` is the top-level class for most objects on the site. For my app, `SavedThing` represents any link or comment that a user has saved to their reddit profile.

These records also have timestamps. Attributes include:

- `type` - used for single-table inheritance, and is determined by the `kind` value returned in the response. This is set before the record is saved. Values will be either `"Comment"` or `"Link"`
- `reddit_id` - string based on the `reddit_id` value in the data returned.
- `payload` is a catch all JSON field, containing all the data returned when requesting a saved thing for the first time from the API.

### `Comment`

A comment-type has attributes that may not be found in a link-type thing. These attributes are found in the `payload`, and include things such as `body`, `link_title`, `link_id`, and `link_url`.

### `Link`

Link-type objects have unique attributes, too. These include `title`, `url`, `permalink`, `selftext`.

## `UserSavedThings`

This is a table used to join `User` and `SavedThing` records through a `has_many :through` relationship. This also helps avoid duplicate entries in the `saved_things` table. If requesting a user's saved things, and one item is already present under `saved_things`, then the `saved_thing_id` will be fetched, rather than creating a new one (along with a new `SavedThing` record). From there, the `user_id` is set based on the id of the currently logged in user for the session.
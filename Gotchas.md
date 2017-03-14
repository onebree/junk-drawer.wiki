# Gotchas

Problems I've ran into during the course of this project.

## Invalid authorization with omniauth-reddit

2017-03-13

Expected: When logged into Reddit, authorizing the app should redirect you to the app's root path

Actual: Authorization failed, with the error:

```
omniauth: (reddit) Authentication failure! invalid_credentials: OAuth2::Error, invalid_grant: {"error": "invalid_grant"}
```

The issue lies in the gem omniauth-oauth2, which omniauth-reddit depends on. Users of the gem experienced
a similar error message with other strategies. They found that downgrading to omniauth-oauth2 v 1.3.1 is
a temporary workaround. The issue has not been addressed in the gem.

I added the following to my Gemfile:

```rb
gem 'omniauth-oauth2', '~> 1.3.1'
```

https://github.com/intridea/omniauth-oauth2/issues/81
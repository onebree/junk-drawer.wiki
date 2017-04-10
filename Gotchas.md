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

## ActiveJob: Unsupported argument type

2017-04-10

Desired behavior: Pass a `Redd::Models::Session` object as an argument for a job, and use the session information to request data from Reddit.

Actual behavior: Status code 500, with the error:

```
ActiveJob::SerializationError in SavedThingsController#collect
Unsupported argument type: Redd::Models::Session
```

I googled the error message, which brought me to its page in the Rails API docs:

http://api.rubyonrails.org/classes/ActiveJob/SerializationError.html

Jobs can accept several types of arguments, including strings, numbers, and booleans. It also accepts any object that can be represented as a Global ID, such as ActiveRecord models. The object I was trying to pass could not be represented as a Global ID.

As a workaround, I passed the session's `access_token` (a string) to the job, and used that to create a new session using Redd's API.
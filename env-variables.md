# Setting up environment variables

Thanks to the [dotenv](https://github.com/bkeepers/dotenv), we can add and use env variables in development, without relying on the ones set in production (in Heroku). And by setting our own variables in development, we do not need to rely on the production app, or affect it in any way.

Start off by creating a `.env` file in the project's root. This file should not be committed to git!

Your finished file should look like this:

```
REDDIT_KEY=xxxxx
REDDIT_SECRET=xxxxx
REDIRECT_URI="http://127.0.0.1:3000/redirect"
JUNK_DRAWER_USERNAME=xxxxx
JUNK_DRAWER_PASSWORD=xxxxx
```

## Authentication

Since the app exercises [HTTP Digest authentication](http://api.rubyonrails.org/classes/ActionController/HttpAuthentication/Digest.html), a username and password are required to access anything past the landing page. For ease of development, you can set these credentials to something simple, like `jd` (for "junk-drawer").

```
JUNK_DRAWER_USERNAME=xxxxx
JUNK_DRAWER_PASSWORD=xxxxx
```

## Reddit app

Next, you need to create a new app on Reddit. Each app has its own `redirect_uri`, so there should be one app for production (and there is), and one for development.

Log into Reddit, and visit the [apps settings page](https://www.reddit.com/prefs/apps/).

Scroll down to the bottom and click "create another app..."

- Enter a name for the app
- Select "web app" for the type of application.
- Fill in the description.
- Fill in "about" with `https://github.com/onebree/junk-drawer`
- For "redirect uri", enter: `http://127.0.0.1:3000/redirect`

And click "create app".

You'll be shown a couple credentials that you need to add to the `.env` file. The client id (or key) is to the right of the app icon, under "web app". The secret is shown below with some other data.

```
REDDIT_KEY=xxxxx
REDDIT_SECRET=xxxxx
REDIRECT_URI="http://127.0.0.1:3000/redirect"
```

Make sure the `REDIRECT_URI` matches the one that you added on Reddit. As well as the other credentials, too!
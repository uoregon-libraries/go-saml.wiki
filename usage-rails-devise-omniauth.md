The Rails setup is out of scope, but I'm using this against our [Spotlight][1]
repo, so however it's set up is how you'd set up the Rails side.

First, set up your `vars` file so that it has at least one *actual username*,
the SP URL, and of course the URL it will listen on. e.g.,

```
export IDP_USERS=bobo,jdoe
export IDP_BASE_URL=http://localhost:8000
export IDP_SERVICE_URL=http://localhost:3000/users/auth/saml/metadata
```

This would make your IDP service listen on port 8000, and provide fake
credentials for "bobo" and "jdoe". The passwords will be the same as the
usernames.

Run the service: `make && source vars && ./bin/ipd`

From Rails, you'll log in as one of the provisioned users and you're good to
go! Sort of. I suspect this repo isn't quite set up properly or something, but
maybe Rails is being weird, I'm not sure. You actually have to log in *twice*.

So:

1. Visit the Rails site
2. Follow its login link
3. Fill out the form and submit
4. You'll be presented with some raw JSON for some reason: ignore this and
   close the tab
5. Open the Rails site again, and follow its login link again
6. You should now be redirected properly, and Rails should show you as being
   logged in

[1]: <https://github.com/uoregon-libraries/digital-exhibits-spotlight>

# LoginPage (superseded)

This was an earlier attempt at an Android sign-in screen with a diary. Its ideas now live in **[LoginMate](https://github.com/ShahzebFaisal5649/LoginMate)**, which is the maintained app.

The code here is kept for history and is not a buildable project: the Gradle settings file, root build file, version catalog and wrapper were never committed.

Known problems in this code, not fixed here:

- Registration saves the password in plain text to `SharedPreferences`, while sign-in reads a database table that registration never writes, so a new account cannot sign in.
- The diary screens use different database names and several are not declared in the manifest.
- The diary list does not display entry contents.

Use LoginMate instead.

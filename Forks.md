Here is where we explain what modifications we made to our Ushahidi API and client forks.


## API

* Extracted a bunch of config variables to be read from env vars:
  * `AWS_KEY`
  * `AWS_SECRET`
  * `AWS_REGION`
  * `AWS_VERSION`
  * `AWS_BUCKET`


## Client

The client attempts to pull the configured languages as translated strings from Transifex. They are not available publicly, so the corresponding JS promise will get rejected and throw an error. We caught that error and some others to avoid crashing various sections of the app.

However, if you have access to the Transifex repository containing the strings, you may configure you `TX_USERNAME` and `TX_PASSWORD` env vars to make sure `gulp` pulls the translations correctly at build time.
This page will give a few more details about setting up Ushahidi on Heroku, as well as the traps and gotchas we discovered so far.

### Pipelines set up

We are using a staging + production set up. Staging is automatically built from the `master` branch of the connected repository.


### Heroku add-ons

For the API: ClearDB MySQL & Heroku Scheduler.
For the client: none.


### Get your MySQL connection details

When you add a ClearDB add-on, the connection string is automatically stored in an env var. Go to app settings -> "Reveal Config Vars" -> take a note of the `CLEARDB_DATABASE_URL` value. That's your connection string, following the format `mysql://<user>:<password>@<host>/<database>?reconnect=true`


### Troubleshooting

* Uploaded images don't get stored (API times out or throws a PHP exception on `/media` endpoint)
  Create a `httpdocs/.user.ini` file in your API repository with the following content (adjust as you see fit):
  ```
  upload_max_filesize = 10M
  post_max_size = 10M
  max_execution_time = 0
  ```
  These are your PHP settings that will get applied by Heroku at runtime.

* If the above fix doesn't get you through, you might need to adjust your dyno settings. There's a helper command in the wrapper script: `python cli.py heroku_adjust_upload`. This will assume you have the heroku toolbelt installed and set up:
  ```
  Usage: cli.py heroku_adjust_upload [OPTIONS]
  
  Options:
    -a, --app TEXT       Heroku app name
    -l, --limit INTEGER  Max photo upload size
    --help               Show this message and exit.
  ```
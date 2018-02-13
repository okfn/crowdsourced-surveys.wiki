Welcome!

This wiki will attempt to document the entire process of setting up a crowdsourcing platform. To accomplish this, we used a few different components:

* [Ushahidi](http://ushahidi.com/) for the surveys. This is split in two parts:
  * [Ushahidi API](https://github.com/ushahidi/platform) – a PHP application built on top of [Kohana](https://kohanaframework.org/) framework
  * [Ushahidi web client](https://github.com/ushahidi/platform-client) – an Angular JS app running in browser
* A [collection of scripts](https://github.com/okfn/crowdsourced-surveys) used to:
  * Seed the initial form(s) attributes using an API wrapper and a JSON data file
  * Seed random fake data for testing purposes
  * Smoke test the API (check if online, if authentication works, if response time is not too long etc.)
* Heroku for deployment, with two deployment pipelines:
  * API pipeline, connected to our own GitHub fork of the Ushahidi API
  * Frontend pipeline, also connected to our frontend fork
* Amazon S3 for storing media files (we also collect pictures of the crowdsourced items)
* GitHub pages, for a [static wrapper embedding a form of our choice](https://github.com/okfn/crowdsourced-surveys/tree/gh-pages)


## Installation

1. Create [a new Heroku pipeline](https://dashboard.heroku.com/pipelines/new) for the API, set a name for it and connect it to a GitHub repository containing the Ushahidi API source code.
2. Create [a new Heroku pipeline](https://dashboard.heroku.com/pipelines/new) for the web client, set a name for it and connect it to a GitHub repository containing the Ushahidi client source code.
3. Check the [[heroku|heroku]] wiki page for instructions about setting up the environment there.
4. Access the MySQL database of your API using the tool of your choice, and read from the table `oauth_clients` the client secret corresponding to the `ushahidiui` client. Take a note of that.
5. Clone the [API wrapper repository](https://github.com/okfn/crowdsourced-surveys). Create a `.env` file based on the [example provided](https://github.com/okfn/crowdsourced-surveys/blob/master/.env.example). Fill in your user credentials and the secret obtained in the previous step. Then follow the rest of the instructions in the [repository README file](https://github.com/okfn/crowdsourced-surveys/blob/master/README.md).
6. Test if everything went ok by using the `test` command like this:

    ```
    $ python cli.py test -apt
    Token OK
    API is online
    Time elapsed: 0:00:00.250991
    ```
7. If your output is similar to the above, you have successfully set up your local environment.

----

For detailed and extra information about a specific topic, visit their dedicated pages in this wiki.
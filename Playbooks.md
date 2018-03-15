## Healthcheck is down

* Is the application responding to HTTP requests? `curl -v https://printerfacts.herokuapp.com`
* Is Heroku having any runtime issues? https://status.heroku.com
* Do the console logs have any useful hints? `heroku logs -a printerfacts`
* If none of the above help: `heroku ps:restart -a printerfacts`
Each bot/scraper may store data in its own local SQLite database. We use [scraperwiki-python](https://github.com/sensiblecodeio/scraperwiki-python) to interact with it. A common pattern is to store a record of things we already know about in a database and then perform an action (e.g: send a notification) when a new thing (that isn't already in the database) is found.

Because the data is essentially disposable and there is no mechanism to apply migrations to a DB, sometimes we need to delete the DB and do a clean run. For this case, it is common for bots/scrapers to include a way to turn notifications off, or disable some functionality on the basis we are initializing an empty DB and don't want to flood slack/GitHub with spurious notifications about everything we scrape or discover. e.g:

* https://github.com/DemocracyClub/boundary-bot/blob/5eecc557e7d5887c341331879294967ea012e619/scraper.py#L11
* https://github.com/chris48s/OS-AddressBase-Releases-Scraper/blob/0cc6c49c6e25412779adb6b5249be1f28d7f5e9c/scraper.py#L12

Because bots are automatically updated from Github, we need to commit the settings change and revert it after the next run. e.g:

* https://github.com/chris48s/Ubuntu-AMI-Scraper/commits/master?&since=2018-12-13&until=2018-12-14
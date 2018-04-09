# Settings
## File location
`/private/Conf/settings.yaml`

## Settings
* `database`
    * `host`: Hostname of the MySQL Database (string)
    * `username`: Username of the MySQL User (string)
    * `password`: Password of the MySQL User (string)
    * `database`: Name of the MySQL Databsae (string)
    * `prefix`: Optional table prefix used to select data from the database (string)
* `defaultLanguage`: The language that is the the default. Currently supporting `nl` and `en` (string)
* `groupName`: The name of the group this site is for (string)
* `dev`: Whether this site is currently in a development/testing environment (bool)
* `ssl`: Whether or not SSL is enabled / forced (bool)
* `google-analytics`: The UA property code of the Google Analytics property you want to add (string)
* `google-tagmanager`: The cod of your GTM container you want to add. If this one is set, the google-analytics setting is ignored (string)
* `cdn`
    * `host`: The FTP hostname of your CDN (string)
    * `username`: FTP Username of your CDN (string)
    * `password`: FTP Password of your CDN (string)
    * `ssl`: Whether or not SSL is enabled for your CDN (bool)
    * `enabled`: Whether or not a CDN is enabled (bool)
* `cron-hash`: Security hash to check if the cron that is called is called securely by your system (string)
* `facebook`:
    * `enabled`: Whether or not Facebook integration is enabled (bool)
    * `appId`: The appId of the Facebook integration app (string)
    * `appSecret`: The appSecret of the Facebook integration app (string)
    * `graphVersion`: Version of the graph API of Facebook (string)
    * `token`: Access token for your automated Facebook integration (string)
    * `page`: The name or page ID of the page which should be synced (string)
* `exceptions`:
    * `handler`: The handler which handles a throwable when it occurs. Currently only `mail` is supported (string)
    * `address`: The e-mail address where the Exception email is send to when `handler=mail` (string)
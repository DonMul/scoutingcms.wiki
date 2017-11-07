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
* `ssl`: Whether or not SSL is enabled / forced (bool)
* `google-analytics`: The UA property code of the Google Analytics property you want to add (string)
* `google-tagmanager`: The cod of your GTM container you want to add. If this one is set, the google-analytics setting is ignored (string)
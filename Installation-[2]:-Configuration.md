## Alter your config

Once you have the files, you need to navigate into the `config/` folder and update the details.

Rename all the files to remove 'default' from the filename
i.e. `database.default.php` becomes `database.php`

## Setup your database

Add the database user's credentials to `database.php` in the `config/` folder you were just in.

To use the automated schema installation in the next step, you need a database user with the following permissions:
* `SELECT`
* `INSERT`
* `UPDATE`
* `DELETE`
* `CREATE`
* `ALTER`
* `DROP`
* `INDEX`
* `REFERENCES`

If you want to install the database schema yourself (and manage any future migrations manually) then you can omit the `CREATE`, `ALTER`, `DROP`, `INDEX` and `REFERENCES` privileges.

## Installing database schema & Creating first Admin user

In your web browser, navigate to `/install` and follow the on-screen instructions.

(for example, if you're hosting the rota on the subdomain `rota.example.com`, open your web browser to `https://rota.example.com/install`

## Automated notifications

In order to use automated notifications, you'll need to run the daily job (`cron/daily.sh`) using [cron](https://linux.die.net/man/1/crontab) (or similar scheduling service).
You can choose what time the notifications are sent by changing the time the job runs.

To send notification at 9am in the morning, add the following in your crontab file (replacing the underscored_words with your configuration, which will depend on your host).

```
0 9 * * * /path_to_the_rota/cron/daily.sh site_base_url secure_token_from_settings
```

It should end up look something like:

```
0 9 * * * /var/www/rota.example.com/cron/daily.sh https://rota.example.com pz1X51PLyoZw-eCZIKPH8iw_Ufenjn
```

> Note: cron jobs use the following syntax - * means every)
> ```
> # +---------------- minute (0 - 59)
> # |  +------------- hour (0 - 23)
> # |  |  +---------- day of month (1 - 31)
> # |  |  |  +------- month (1 - 12)
> # |  |  |  |  +---- day of week (0 - 6) (Sunday=0)
> # |  |  |  |  |
>   *  *  *  *  *  command to be executed
> ```
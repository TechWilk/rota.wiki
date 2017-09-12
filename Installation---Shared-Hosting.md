# Installation - Shared Hosting

Rota is designed for most of its files to be stored **outside** of the webroot folder. This is considered best practice and provides a level of security hardening by reducing the attack service of the webapp.

> NOTE: Depending on your host, your webroot folder may be called `public`, `html`, `public_html`, `httpdocs` or a number of other possibilities. Throughout this guide, we shall refer to your webroot folder as `public`, so remember to substitute this with your folder name.

## Install with Git

If you have SSH access to your server, Git is the easiest method to use to install Rota. Simply navigate to your webroot's parent folder and run the following command (note the fullstop/period at the end).

```
git clone https://github.com/TechWilk/rota.git .
```

### My webroot folder isn't called `public`

You have a number of options if your webroot folder isn't called public, either:
- Delete your existing webroot folder and create a symbolic link to the `public` folder. **(recommended)**
  - Run `ln -s public public_html` (replacing `public_html` with your webroot folder's name)
  - This should persist between updates of Rota, meaning you only have to run the command once (when you first install).
- Delete your existing webroot folder and rename `public` to the old folder's name.
  - You'll have to do this manually every time you update Rota.
- Figure out how to redirect requests into the public folder using .htaccess or Nginx config (then update this Wiki with instructions!) [possible help](https://docs.bolt.cm/3.3/howto/troubleshooting-outside-webroot#option-5-use-htaccess-to-change-the-web-root)

## Alter your config

Once you have the files, you need to navigate into the `config/` folder and update the details.

Rename all the files to remove 'default' from the filename
i.e. `database.default.php` becomes `database.php`

## Setup your database

coming soon...

## Creating first Admin user

coming soon...
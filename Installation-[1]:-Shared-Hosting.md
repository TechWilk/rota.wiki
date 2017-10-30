# Stage 1 (for Shared Hosting)

Rota is designed for most of its files to be stored **outside** of the webroot folder. This is considered best practice and provides a level of security hardening by reducing the attack service of the webapp. The directory structure will probably end up looking something like this:

```
my_site.com/
- data/
- cgi_bin/
- public_html/ > rota/public/ (as a symbolic link)
- rota/
  - config/
  - public/
  - src/
  - templates/
  - etc...
```

> NOTE: Depending on your host, your webroot folder may be called `public`, `html`, `public_html`, `httpdocs` or a number of other possibilities. Throughout this guide, we shall refer to your webroot folder as `public_html`, so remember to substitute this with your folder name.

***

## Command Line: Install with Git

If you have SSH access to your server, Git is the easiest method to use to install Rota. Simply navigate to your webroot's parent folder and run the following command. This will create a folder called rota with everything inside.

```
git clone https://github.com/TechWilk/rota.git
```

### Allow access from the internet
Currently it should be impossible to access any of the rota webpages or files across the internet. We need to link the `public` folder (in the rota folder you've just downloaded) to the webroot of your site. (replacing `public_html` with your webroot folder name)

First up, rename your existing webroot folder (in case you want it back later)
```
mv public_html{,.bk}
```
Then create the symbolic link
```
ln -s rota/public public_html
```

> NOTE: It is perfectly possible to access Rota as a subdirectory on your site (i.e. mysite.com/rota, rather than rota.mysite.com). In this case, make the symbolic link to the subfolder of your choice, rather than the webroot, and the above command would read `ln -s rota/public public_html/rota`

### Install dependencies
We rely on some other awesome open source projects to make Rota great. You’ll need to install these using [Composer](https://getcomposer.org/doc/00-intro.md).
```
composer install --no-dev --optimize-autoloader
```

### Admire you're handiwork!

That should be it! The files for Rota are now installed on the server.

Next up, [[Installation [2]: Configuration]]

***

## Install Manually: Don't have access to the command line?

Don't worry, it's still possible to install Rota, though updates will become a very manual process. You can download a `.zip` or `.tar.gz` file from Github, then copy all the folders onto your web host manually. 

If you are able to create symbolic links, this is still the preferred method of installation. You want to replace the host's webroot folder (`public_html`, or equivalent) with a symbolic link to the `public` folder.

If you can't create symbolic links there are a couple of methods you can use to expose Rota to the internet.
- Delete the existing webroot folder and rename the existing `public` folder to take its place.
- Redirect requests into the public folder using .htaccess or Nginx config (then update this Wiki with instructions!) [possible help](https://docs.bolt.cm/3.3/howto/troubleshooting-outside-webroot#option-5-use-htaccess-to-change-the-web-root) (**not** recommended - use as a last resort if nothing else works)

### Time to configure

You've made it through stage 1. Next up, [[Installation [2]: Configuration]].
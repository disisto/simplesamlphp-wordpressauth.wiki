# SimpleSAMLphp WordpressAuth

SimpleSAMLphp module to use WordPress as a SAML 2.0 Identity Provider.

WordpressAuth is a <a href="https://github.com/simplesamlphp/simplesamlphp">SimpleSAMLphp</a> authentication module, that allows to use the WordPress user database as the authentication source. The code was written for MySQL/MariaDB.

<img src="https://raw.githubusercontent.com/disisto/simplesamlphp-wordpressauth/master/img/simplesamlphp-sp-demo-app.gif">

---

## Content

- [Requirements](#requirements)
- [Installation](#installation)
  - [Download](#download)
     - [cURL](#curl)
     - [wget](#wget)
     - [git](#git)
  - [Enable Module](#enable-module)
  - [Adding database credentials](#adding-database-credentials)
  - [Switch authentication source](#switch-authentication-source)
- [Testing](#testing)
- [Credits](#credits)

---

## Requirements

| Component | Minimum | Tested | Notes |
|-----------|---------|--------|-------|
| SimpleSAMLphp | 2.x | 2.4.3 | 2.0.x should work |
| WordPress | 5.0+ | 6.8.3 | Requires v0.2.0 for WP 6.8+ |
| PHP | 7.4+ | 8.4 | - |
| Database | MySQL 5.7+<br>MariaDB 10.3+ | MariaDB 12.0.2 | - |

**Password Hash Support**: phpass (legacy), BCrypt (standard), BCrypt with `$wp$` prefix (WordPress 6.8+)

---

## Installation

When authentication occurs, the visitor is redirected to the Identity Provider (IdP) for login. Therefore, upload the `wordpressauth` folder and its contents into the module folder on your IdP.

```/var/simplesamlphp/modules/```

This is the default installation path. If your path is different, select the appropriate path.

---

#### Download

Let's download, unzip and move the needed files to it's destination. Choose the tool you prefer.

#### cURL

Open the right path:<br>
```cd /var/simplesamlphp/modules/```<br>

Download the repository via cURL<br>
```sudo curl -LJO https://github.com/disisto/simplesamlphp-wordpressauth/archive/refs/heads/master.zip```<br>

Unzip the downloaded repository<br>
```sudo unzip simplesamlphp-wordpressauth-master.zip```<br>

Move the desired folder to the correct path<br>
```sudo mv simplesamlphp-wordpressauth-master/wordpressauth/ .```<br>

Delete the unnecessary files<br>
```sudo rm -R simplesamlphp-wordpressauth-master*```<br>

#### wget

Open the right path:<br>
```cd /var/simplesamlphp/modules/```<br>

Download the repository via wget<br>
```sudo wget https://github.com/disisto/simplesamlphp-wordpressauth/archive/refs/heads/master.zip```<br>

Unzip the downloaded repository<br>
```sudo unzip master.zip```<br>

Move the desired folder to the correct path<br>
```sudo mv simplesamlphp-wordpressauth-master/wordpressauth/ .```<br>

Delete the unnecessary files<br>
```sudo rm -R simplesamlphp-wordpressauth-master/ master.zip```<br>


#### git

Open the right path:<br>
```cd /var/simplesamlphp/modules/```<br>

Download the repository via git<br>
```sudo git clone https://github.com/disisto/simplesamlphp-wordpressauth.git```<br>

Move the desired folder to the correct path<br>
```sudo mv simplesamlphp-wordpressauth/wordpressauth/ .```<br>

Delete the unnecessary files<br>
```sudo rm -R simplesamlphp-wordpressauth/```<br>

---

### Enable Module

In order to enable the module, we need to adjust the config.php and adjust the following entry:

File: ```/var/simplesamlphp/config/config.php```

from:

```
    'module.enable' => [
        'exampleauth' => false,
        'core' => true,
        'admin' => true,
        'saml' => true
    ],
```

to

```
    'module.enable' => [
        'wordpressauth' => true,
        'exampleauth' => false,
        'core' => true,
        'admin' => true,
        'saml' => true
    ],
```

This can be done comfortably with the stream editor **sed**.

Enable module:
```sed -i "/   'module.enable' => \[/a\        'wordpressauth' => true," /var/simplesamlphp/config/config.php```

Disable module:
```sudo sed -i "/'wordpressauth' => true/d" /var/simplesamlphp/config/config.php```

---

### Adding database credentials

In this section we need to provide the database credentials so that our Identity Provider (IdP) can access it.

File: ```/var/simplesamlphp/config/authsources.php```

from:

```
    'admin' => [
        // The default is to use core:AdminPassword, but it can be replaced with
        // any authentication source.

        'core:AdminPassword',
    ],
```

to

```
    'admin' => [
        // The default is to use core:AdminPassword, but it can be replaced with
        // any authentication source.

        'core:AdminPassword',
    ],

    'wpauthinstance' => [
        'wordpressauth:WordpressAuth',
        'dsn'         => 'mysql:host=localhost;port=3306;dbname=<DATABASE NAME>',
        'username'    => '<DATABSE USERNAME>',
        'password'    => 'DATABSE PASSWORD>',
    ],
```


Locate the actual ```hostname``` of the server hosting your MySQL/MariaDB database and replace the placeholder ```localhost``` with this ```hostname```.

If your MySQL/MariaDB instance is configured to use a port other than ```3306```, modify the entry ```3306``` with the appropriate port number.

Within your WordPress ```wp-config.php``` file, find the entry for the database name and replace the placeholder ```<DATABASE NAME>``` with the actual name of your database as specified in the wp-config.php.

Similarly, within the ```wp-config.php``` file, identify the entry for the database username and replace ```<DATABASE USERNAME>``` with the real database username from your wp-config.php.

Lastly, in your ```wp-config.php``` file, locate the entry for the database password and replace ```<DATABASE PASSWORD>``` with the accurate database password associated with your WordPress installation.

---

### Switch authentication source

Now we just need to tell the Identity Provider (IdP) to use our new authentication source for the next login.

File: ```/var/simplesamlphp/metadata/saml20-idp-hosted.php```

```
    'auth' => 'example-userpass',
```

to

```
    'auth' => 'wpauthinstance',
```

Switch to ```wpauthinstance```:
```sudo sed -i "s/'auth' => 'example-userpass',/'auth' => 'wpauthinstance',/" /var/simplesamlphp/metadata/saml20-idp-hosted.php```

Switch to ```example-userpass```:
```sudo sed -i "s/'auth' => 'wpauthinstance',/'auth' => 'example-userpass',/" /var/simplesamlphp/metadata/saml20-idp-hosted.php```


Congratulations! 🎉 If you now request the login prompt, you will authenticate against your WordPress database.

---

## Testing

Both your Service Provider (SP) and your Identity Provider (IdP) instance should now be able to authenticate against the WordPress database using the valid credentials.

You can run the test under the following tab in the SimpleSAMLphp admin menu:<br>
```https://<-your-domain->/module.php/admin/test```

In addition, the file simplesamlphp-sp-demo-app.php is located in the tests folder. Upload the file to the location where the magic will take place and play around with it.

---

## Credits

Big thanks to <a href="https://github.com/OliverMaerz/WordpressAuth">Oliver Maerz</a> for the initial inspiration and <a href="https://github.com/Financial-Edge/simplesamlphp-module-wordpressauth/tree/master">Financial-Edge</a> for the extensions to the original.

---

This project is not affiliated with <a href="https://simplesamlphp.org/">SimpleSAMLphp</a>, <a href="https://wordpress.com/">WordPress</a> and/or <a href="https://mariadb.org/">MariaDB</a>.<br>All mentioned trademarks are the property of their respective owners.
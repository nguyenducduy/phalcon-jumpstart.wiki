# Installation

## Requirements
- Apache >= 2.0
- Enable Apache mod_rewrite
- PhalconPHP Framwork >=1.3.4
- PHP >=5.4 (extension: Pdo, mbstring, openssl)
- Sphinx Search Engine 2.2.+ ((Optional))
- [Sphinx Search](http://sphinxsearch.com/) (Optional)
- libODBC x64 install CentOS: yum install unixODBC unixODBC-devel postgresql-libs (dependencies of SphinxSE)

## Supported Image Libraries
- GD Library (>=2.0)
- Imagick PHP extension (>=6.5.7)

## Supported Crypt Libraries (using for encrypt cookie)
- PHP-mcrypt Extension

### CONFIGURE WEBSITE
On first clone this source from github, open file ***/conf/global.php*** and change MySQL connect information.

```
'app_db'          => [
    'adapter'     => 'Mysql',
    'host'        => 'localhost',
    'username'    => 'root',
    'password'    => 'root',
    'name'        => 'phalconjumpstart',
    'prefix'      => 'fly_'
],
```
Defined website base path to your site domain

```
'app_baseUri'     => 'newpj.site',
'app_resourceUri' => 'newpj.site',
```

Then open file ***/public/index.php*** to change cookie domain and default timezone

```
date_default_timezone_set('Asia/Bangkok');
ini_set('session.cookie_domain', '.newpj.site');
```

### START THE INSTALLATION
Open a browser and type the path to the website that you have configured in the ***/conf/global.php*** file above. For example, enter path ***http://newpj.site*** and you will be see button ***Install*** on home page then click it.
![Phalcon Jumpstart Installation](http://phalconjumpstart.com/uploads/post/2015/05/phalcon-jumpstart-installation.png)

Follow step by step to complete installation.
Have fun.

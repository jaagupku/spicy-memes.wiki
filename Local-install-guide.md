# Environment

## Getting the code

Clone the git repository 

    $ git clone https://github.com/jaagupku/spicy-memes.git

## Set up apache

1. Download and install [XAMPP](https://www.apachefriends.org/index.html)
2. Change project folder in apache config.
Config file is at `..\xampp\apache\conf\httpd.conf`, change values `DocumentRoot "your project location here\public_html"` and `<Directory "your project location here\public_html"`.

Example `<Directory "C:\Folder1\otherstuff\spicy-memes\public_html"`

![Config changes](http://i.imgur.com/vOr0jhk.png)

# Config files

Note: All config file templates can be found in `..\configs\` folder.

## Setting up database

Launch XAMPP and start Apache and MySQL services. Then go to `localhost/phpmyadmin` in your browser. There create new database. Select created database and from menu import `..\sql\spicymemes_structure.sql` and for test data import `..\sql\spicymemes_test_data.sql`.

Now enter database details in database config file at `..\public_html\application\config\database.php` ([in depth](https://www.codeigniter.com/user_guide//database/configuration.html)).

## Cloudinary API details

Create new config file in `..\public_html\application\config\` folder with name `cloudinary.php`. Copy paste code below in there.

    <?php
    defined('BASEPATH') OR exit('No direct script access allowed');
    \Cloudinary::config(array(
        'cloud_name' => 'Cloud name here',
        'api_key' => 'API Key here',
        'api_secret' => 'API Secret here'
    ));
    ?>

If you are not part of development team, then you have to create your own [Cloudinary](http://cloudinary.com/) account and change picture meme test data.

## Facebook API config

Create new config file in `..\public_html\application\config\` folder with name `facebook.php`. Copy paste code below in there.

    <?php
    defined('BASEPATH') OR exit('No direct script access allowed');
    define("API_VERSION", "{version}");
    define("FB_API_KEY", "{facebook app id}");
    define("FB_API_SECRET", "{facebook api secret}");

And fill in the details.

## Email config

As before, create new config file in `..\public_html\application\config\` folder with name `email.php`. Copy paste code below in there.
    
    <?php
    
    $config['protocol'] = 'smtp';
    $config['smtp_host'] = '';
    $config['smtp_port'] = 465;
    $config['smtp_user'] = '';
    $config['smtp_pass'] = '';
    $config['mailtype'] = 'html';
    $config['charset'] = 'utf-8';
    $config['from'] = ''; 
    
And fill in missing values.

# Testing your installation

Start XAMPP Apache and MySQL services, if you have not done so already.
Open your browser and type `localhost` in address. You should see webapp.
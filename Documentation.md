# Wordpress auto poster in PHP
* This script use Symfony\Component\Yaml\Yaml;
* You need to put this script in root folder of wordpress installation
## These folder/files are mandatory
* data/first-names.txt
* data/vendor for yaml symfony
* data/handle_images/PHPImage.php

> wp_create_post($title,$content,$category,$author=1)
`wp_create_post('test','test',array(1),[1]);`

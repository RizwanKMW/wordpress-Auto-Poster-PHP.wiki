# Wordpress auto poster in PHP
* This script use Symfony\Component\Yaml\Yaml;
* You need to put this script in root folder of wordpress installation
## These folder/files are mandatory
* data/first-names.txt
* data/vendor for yaml symfony
* data/handle_images/PHPImage.php
***
### Create a new post
> Syntax
 wp_create_post($title,$content,$category,$author=1) <br/>
`wp_create_post('test','test',array(1),[1]);`

### Create New Comment
> Syntax
wp_create_comment($email,$content,$post_id,$date='Y-m-d H:i:s') <br/>
`wp_create_comment('abcdef@gmail.com','Nice Product',531,'[2022-06-01 10:55:07]');`

### Create New Comment
> Syntax
wp_create_comment_reply($comment_parent_id,$post_id,$reply,$email = "abcdef@gmail.com",$comment_author="olha",$date='Y-m-d H:i:s') <br/>
`wp_create_comment_reply(1,1,'hello world',"abcdef@gmail.com","olha",'2022-05-01 12:25:22')`

### Upload media to wp
> Syntax
wp_upload_file($file_path) <br/>
`wp_upload_file('https://getnow.pk/wp-content/uploads/2019/01/BM10-Mini-Quad-Band-Phone.jpg');`

### Post Thumbnail set
> Syntax
set_post_thumbnail( $postid, $attachmentid );<br/>
`set_post_thumbnail( 1, 10);`

### Check if remote file exist or not
> Syntax
checkRemoteFile($url)<br/>
`checkRemoteFile('https://leadmcqs.com');`

### Check if string contains any world from given array
> Syntax
is_string_contains($array,$string);<br/>
`is_string_contains(array("hello","john",'optional'),"hello world");`

### Get WordPress gravatar image link
> Syntax
get_gravatar_image_link($email='abcdef@live.com',$size=100);<br/>
`get_gravatar_image_link('filereal@live.com',100);`


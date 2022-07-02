# Wordpress auto poster in PHP
* This script use Symfony\Component\Yaml\Yaml;
* You need to put this script in root folder of wordpress installation
## These folder/files are mandatory
* data/first-names.txt
* data/vendor for yaml symfony
* data/handle_images/PHPImage.php [Documentation](https://github.com/kus/php-image)
***
### Create a new post
> Syntax
 wp_create_post($title,$content,$category,$author=1) <br/>
`wp_create_post('test','test',array(1),[1]);`

### Create New Comment
> Syntax
wp_create_comment($email,$content,$post_id,$date='Y-m-d H:i:s') <br/>
`wp_create_comment('abcdef@gmail.com','Nice Product',531,'[2022-06-01 10:55:07]');`

### Reply to Comment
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

### Image resize and fit to parent image
> Syntax
image_resize_and_fit($container_image,$resize_image,$xs,$yx,$resizePixels);<br/>
`image_resize_and_fit('https://img.freepik.com/free-photo/grunge-paint-background_1409-1337.jpg?w=2000','https://images.priceoye.pk/google-pixel-5a-5g-pakistan-priceoye-j12jk.jpg',120,80,$resizePixels=900);`<br/>
`header('Content-type: image/png');
imagejpeg($im); //direct output to screen OR
imagejpeg($im,'OUTPUT.PNG');` //save the image

### Get Random file from folder
> Syntax
get_random_file_from_folder($folder_path);<br/>
`get_random_files_from_folder('data/myfiles');`

### Get random directory from folder
> Syntax
get_random_directory($parent_folder=null);<br/>
`get_random_directory('data/myfiles');`

### Get random names (random names list is in data/first-names.txt)
> Syntax
get_random_names($count=3);<br/>
`get_random_names();`

### Get All users ID'S in array
> Syntax
wp_get_users_ids();<br/>
`wp_get_users_ids()`

### Get One id of random user
> Syntax
wp_get_one_random_user_id();<br/>
`wp_get_one_random_user_id();`

### Update wordpress post modification date to now
> Syntax
wp_update_post_modified($id);<br/>
`wp_update_post_modified(1);`

### Read yaml file from data/yaml.yaml
> Syntax
read_config();<br/>
`read_config();`

### Generate image using PHPImage.php
> Syntax
image_generate();<br/>
`image_generate();`



***

## CRUD operations on wordpress

### Create/Insert Record to database
> Syntax
$obj->wp_db_create_record($table_name,$where); <br/>
`$obj->wp_db_create_record('wp_posts',array('post_author'=>2));`

### Get records from database
> Syntax
wp_db_get_all_results($table_name,$where,$limit);<br/>
`wp_db_get_all_results('wp_posts',array('post_author'=>2),10);`

### Update records to wordpress
> Syntax
wp_db_update_record($table=null,$array=null,$where=null);<br/>
`wp_db_update_record('wp_posts',array('post_author'=>2)`

### Delete records from database
> Syntax
wp_db_delete_record($table=null,$where=null);<br/>
`wp_db_delete_record('wp_posts',array('post_author'=>44));`

### SQL query insert
> Syntax
wp_db_query($sql);<br/>
wp_db_query("Select * from wp_posts");

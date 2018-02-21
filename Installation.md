## Environment Note

- Your code MUST live in `/code` at the root of your hard drive (not /Users/[youruser]/code). This is for consistency among developers. We may change this in the future but for now, that's how it is.

## Installation Steps
- Install [Docker CE for Mac (**Stable channel**)](https://www.docker.com/products/docker#/mac)
- Run Docker
- Edit `Docker Preferences > File Sharing` and add your `/code` folder
- Remove `/Users` and `/Volumes` from File Sharing
- Do **NOT** remove any other existing shared folders
- Click "Apply and Restart" button
- Install Kitematic
  - From the Docker menu item or this URL
    - https://github.com/docker/kitematic/releases
  - **DO NOT download Docker Toolbox!**
- Clone this repo (not the wiki) into `/code/docker`
  - SSH: `git@github.com:packettide/docker.git`
  - HTTPS: `https://github.com/packettide/docker.git`
- Make the script globally accessible by creating a symlink using the following terminal command
  - ln -sf /code/docker/devstack.sh /usr/local/bin/devstack
    - You may have to use `su` to have enough privileges to create this symlink

(* There are / were features in Edge that we're not sure if they rolled into the main release channel so for now, we recommend installing the Edge version)

#### Database Overrides for ExpressionEngine sites
When you change your devstack, it changes the connection details for your database. To make it so you don't have to edit your ExpressionEngine config each time, you can just include that file in your `database.php`, `config.php`, or master config at the bottom like so:
```
if (
	substr($_SERVER['HTTP_HOST'], -9) === '.ngrok.io' ||
	substr($_SERVER['HTTP_HOST'], -10) === '.localhost' ||
	substr($_SERVER['HTTP_HOST'], -5) === '.test' ||
	substr(parse_url($_SERVER['HTTP_HOST'], PHP_URL_HOST), -9) === '.ngrok.io' ||
	substr(parse_url($_SERVER['HTTP_HOST'], PHP_URL_HOST), -10) === '.localhost' ||
	substr(parse_url($_SERVER['HTTP_HOST'], PHP_URL_HOST), -5) === '.test'
) {
		include FCPATH.'_docker/docker.database.php';
}
```

## Usage
Head on over to our [Usage](Usage) page.
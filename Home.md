# Welcome to the jay-portfolio wiki!
This page will hold more information about the internal workings of my portfolio website. 

## Managing content via Contentful
Content is automatically managed by Contentful. To reflect the changes made to the CMS, we need to restart the gatsby service to pull the latest information from Contentful:
`gatsby serve`

## Deployment to production
* Move to the directory where the NGINX pages are loaded: `cd /var/www/html/`
* Remove existing files: `sudo rm -rf ./*` 
* Copy the files from the public folder to the current directory: `sudo cp -r ~/apps/jay-portfolio/public/* .`

Here is all of it in one fancy command:
```
cd /var/www/html/ && sudo rm -rf ./* && sudo cp -r ~/apps/jay-portfolio/public/* .
```
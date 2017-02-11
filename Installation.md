# Installation steps are:
* git clone git@github.com:mkardakov/bookmarker.git .
* docker-compose up -d
* composer install -o
* chmod 0777 storage logs
* cd bin && ./doctrine orm:schema-tool:create

# Getting new version
After you will pull new version of bookmarker dont forget to update your schema using command

cd bin && ./doctrine orm:schema-tool:update -f
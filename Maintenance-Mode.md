## Turning on Maintenance mode

In Heroku, visit Settings and flip the "Maintenance mode" toggle. This will show our template at https://s3.amazonaws.com/clearmyrecord.org/maintenance.html when users visit the application.

## Updating the Maintenance page

1. Make any edits to ./maintenance.html, commit and push to this repository
1. Upload the newly committed file to our clearmyrecord.org S3 bucket at https://s3.amazonaws.com/clearmyrecord.org/maintenance.html
1. Be sure to make the newly uploaded file as publicly readable (click "Make public" on file). This setting is reset for every new upload.

Note: The template URL can be changed by updating the MAINTENANCE_PAGE_URL environment variable in Heroku.
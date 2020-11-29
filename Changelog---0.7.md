# Version 0.7
Version 0.7 brings along some new design features, along with added functionality and bug fixes, all described below.

## Design
* Top bar completely redesigned, for a more modern appearance and design flexibility.![New bar](http://mellemws.my.to/direct/NewMWSBar.png)
* Slightly moved away from W3.CSS and more towards self-written CSS.
* The navbar is now not in the way of page contents so the `<br/>`s are not needed at the beginning of pages anymore.

## Functionality
* Public Directory: A quick and easy way to browse files our users have uploaded to MelleWS.
* Upload Modes: Choose how you want to access your files:
  * Public Directory: Show this file to everyone, in the Public Directory
  * Public Directory (Hidden): File can be downloaded by everyone with the link, but not visible in the Public Directory.
  * User Directory: Only able to be seen and downloaded by the user who uploaded the file.
* Added a Log Out button.
* Added a GitHub-button to the home page
> Note: Users who are not comfortable with their previously uploaded files being shown in the Public Directory can send an [e-mail](mailto:mellewebservices@gmail.com) to get their files removed.
## Bug Fixes
* Fixed an error that occurred in the console almost every time a page was loaded, because the page request function never `return`ed.
* Fixed an issue where relative links (like the ones in the navbar) didn't work when on a second level page (like `/upload/X`)
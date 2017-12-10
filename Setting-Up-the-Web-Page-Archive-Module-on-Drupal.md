## Installing Web Page Archive Module

To install `web_page_archive` module you must [manage your Drupal dependencies with composer](https://www.drupal.org/docs/develop/using-composer/using-composer-to-manage-drupal-site-dependencies).

You can install the module using the following the command:

```bash
composer require "drupal/web_page_archive"
```

Then enable **_web_page_archive_** module via usual methods.

***

#### Installing the HTML Capture Utility

If you wish to use web page archive to capture raw HTML or URLs, there are no additional dependencies needed for HTML capturing. Simply enable the **_wpa_html_capture_** submodule and you are good to go.

***

#### Installing the Screenshot Capture Utility

You can use web page archive to capture screenshots of URLs. You have two browser options. Please see the following guides for getting each setup: 

1. [Installing Headless Chrome or Chromium](Installing-Headless-Chrome-or-Chromium)
2. [Installing PhantomJS](Installing-PhantomJS)

***

## User Permissions

Web Page Archive exposes the following permissions: 

1. `view web page archive results` - Allows users to view capture job results.
2. `administer web page archive` - Allows users to add/edit/delete capture jobs and settings. This should only be granted to trusted users as it has security implications

***

Continue on to [Setting Up a Capture Job &rarr;](Setting-Up-a-Capture-Job)
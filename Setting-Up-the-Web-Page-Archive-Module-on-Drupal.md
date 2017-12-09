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

You can use web page archive to capture screenshots of URLs. You have two options. Please see the following guides for getting it setup: 

1. [Installing Headless Chrome in Web Page Archive](#)
2. [Installing PhantomJS in Web Page Archive](#)

***

## User Permissions

Web Page Archive exposes the following permissions: 

1. `view web page archive results` - Allows users to view capture job results.
2. `administer web page archive` - Allows users to add/edit/delete capture jobs and settings. This should only be granted to trusted users as it has security implications

***

## Configuring Cron for Automatic Runs

If you wish to automatically run captures via cron, see [Configuring cron jobs using the cron command](https://www.drupal.org/docs/7/setting-up-cron-for-drupal/configuring-cron-jobs-using-the-cron-command) for more information on how to setup cron for your site.

To provide the most accurate timing it is recommended to set your system cron settings to run on `* * * * *` (i.e. every minute). This will allow for the most accurate scheduling of capture jobs.

See [crontab.guru](https://crontab.guru) if you need help with crontabs.

The module will still work with less frequent cron runs. It will simply look for any jobs that should have ran since the last cron run.

***

Continue on to [Setting Up a Capture Job &rarr;](Setting-Up-a-Capture-Job)
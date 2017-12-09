_Before proceeding please make sure you have completed these guides:_
  - _[Setting Up the Web Page Archive Module on Drupal](Setting-Up-the-Web-Page-Archive-Module-on-Drupal)_
  - _[Setting Up a Capture Job](Setting-Up-a-Capture-Job)_

***

## Configuring Cron for Automatic Runs

If you wish to automatically run captures via cron, see [Configuring cron jobs using the cron command](https://www.drupal.org/docs/7/setting-up-cron-for-drupal/configuring-cron-jobs-using-the-cron-command) for more information on how to setup cron for your site.

To provide the most accurate timing it is recommended to set your Drupal system cron settings to run on `* * * * *` (i.e. every minute). This will allow for the most accurate scheduling of capture jobs.

See [crontab.guru](https://crontab.guru) if you need help with crontabs.

The module will still work with less frequent cron runs. It will simply look for any jobs that should have ran since the last cron run.

***

## Running Capture Jobs Manually

- Navigate to _/admin/config/system/web-page-archive_.
- In the far right hand column of the archive you wish to start click the dropdown arrow, and click the Start Run button.
- Read the instructions and then click the Start Run button to start the batch processing.
- Depending on the size of your site it may take a little while for this job to run. Note: If you close your browser window the job will not finish. A new run will start all over again.
- You will be navigated to the overview page for that particular capture job upon completion.

***

## Running Capture Jobs via Drush

To start a new run for all web page archive entities:

```bash
drush web-page-archive-capture --all
# or
drush wpa-c --all
```
To start a run for a single web page archive entity, add the config id to the end of the command. For example:

```bash
drush web-page-archive-capture wpa_entity_id
# or
drush wpa-c wpa_entity_id
```

To start a run for a multiple web page archive entities, add the config entity ids to the end of the command. For example:

```bash
drush web-page-archive-capture wpa_entity_id wpa_entity_id_2 wpa_entity_id_3
# or
drush wpa-c wpa_entity_id wpa_entity_id_2 wpa_entity_id_3
```

***

Continue to [Viewing Capture Job Results](Viewing-Capture-Job-Results) &rarr;
_Before proceeding please install and configure web page archive per [Setting Up the Web Page Archive Module on Drupal](Setting-Up-the-Web-Page-Archive-Module-on-Drupal)._

***

## Adding a New Capture Job

- Navigate to `/admin/config/system/web-page-archive`.
- Click `Add Archive` button.
- Set options for your archive:
  - `Label`
    - The name of your archive.
  - `Run capture job automatically`
    - Indicates whether this should should be ran automatically.
  - `Crontab schedule (relative to PHP's default timezone)`
    - Crontab-based schedule for running capture.
    - The field is only displayed if `Run capture job automatically` is set to "Yes".
    - See [crontab.guru](https://crontab.guru/) if you need help with crontabs.
  - `Timeout (ms)`
    - Number of milliseconds to wait between captures.
    - This helps avoid bombarding servers with repetitive connection requests.
  - `Capture Type`
    - `URL`
      - Capture specified URLs.
    - `Sitemap URL`
      - Capture all URLs references in an XML sitemap.
  - `Honor robots.txt restrictions`
    - Whether or not you wish to respect `robots.txt` restrictions.
    - This is highly recommended, especially if you're crawling sites other than your own.
  - `Browser user agent`
    - Which user agent you wish to use when making connections.
  - `URLs to Capture`
    - A list of URL(s) or Sitemap URL(s) you wish to capture from.
- Click `Create new archive` button.
- Upon creation this will redirect you to the edit page for the capture job.

***

## Configuring Capture Utilities

- When editing a capture job you will see a section for capture utilities at the bottom of the page.
- Use the dropdown under the `Capture Utility` section to specify which capture utility you want to use.
- Click `Add` button.
- Fill settings for the capture utility. See the following guides for more information:
  - [Capturing Screenshots](Capturing-Screenshots)
  - [Capturing HTML](Capturing-HTML)
- Click `Add capture utility`.
- You can add additional capture utilities if you choose, but it is recommended to create separate config entities in most cases.

***

Continue to [Capturing Screenshots](Capturing-Screenshots) or [Capturing HTML](Capturing-HTML) &rarr;
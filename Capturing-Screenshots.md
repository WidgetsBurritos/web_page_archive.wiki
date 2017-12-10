_Before proceeding please make sure you have completed these guides:_
  - _[Setting Up the Web Page Archive Module on Drupal](Setting-Up-the-Web-Page-Archive-Module-on-Drupal)_
  - _[Setting Up a Capture Job](Setting-Up-a-Capture-Job)_

***

### Choosing Your Screenshot Capture Tool

Web Page Archive currently supports screenshot capturing using either Headless Chrome/Chromium or PhantomJS.

Headless Chrome is much better at rendering modern CSS than PhantomJS, but is a bit more challenging to get installed depending on your hosting environment. 

See the following guides for help installing each browser:

- [Installing Headless Chrome or Chromium](Installing-Headless-Chrome-or-Chromium)
- [Installing PhantomJS](Installing-PhantomJS)

## Capture Utility Settings

When configuring the screenshot capture utility you can set the following settings: 

- `Browser`
  - Chrome or PhantomJS
- `Capture width (in pixels)`
  - The width of your capture window.
  - This is useful because you can setup multiple jobs to capture the same URLs at different breakpoints (i.e. desktop vs mobile vs tablet).
- `Image type`
  - `png` or `jpg`
- `Browser background color`
  - _(PhantomJS only)_
  - PhantomJS renders the background color to transparent on capture. By setting a value here, you can force it to a solid color here. Defaults to white.
- `Delay`
  - How long to delay before capturing a screenshot. This is helpful if you need to wait for javascript or resources to load.
  - For clarification, this is different than the timeout setting in the main capture utility settings. That timeout is for delays between network connections. This delay is how many milliseconds after a URL has been opened in the browser, do you wait to capture it. 

***

Continue to [Running Capture Jobs](Running-Capture-Jobs) &rarr;
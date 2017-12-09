_Before proceeding please make sure you have completed these guides:_
  - _[Setting Up the Web Page Archive Module on Drupal](Setting-Up-the-Web-Page-Archive-Module-on-Drupal)_
  - _[Setting Up a Capture Job](Setting-Up-a-Capture-Job)_

### Choosing Your Screenshot Capture Tool

Web Page Archive currently supports screenshot capturing using either Headless Chrome/Chromium or PhantomJS.

Headless Chrome is much better at rendering screenshots than PhantomJS, but is a bit more challenging to get installed depending on your hosting environment.

### Installing Headless Chrome or Chromium

Web Page Archive makes use of [Puppeteer - Headless Chrome Node API](https://github.com/GoogleChrome/puppeteer) for interacting with Chrome. Given that it is a Node API, a bit of configuring needs to happen for Drupal to use it:

1. _Node 7.6.0+_ and _npm 4.1.2+_ need to be installed and accessible by the web server on the same machine as Drupal. 
    - Visit [nodejs.org Downloads](https://nodejs.org/en/download/) for recommendations on how to install node.js for your architecture.

2. Chrome dependencies should be installed on your system.
    - See [Puppeteer - Troubleshooting](https://github.com/GoogleChrome/puppeteer/blob/a164524c72443920e0f008d62c5362c08a7794a0/docs/troubleshooting.md) for a list of CentOS and Debian/Ubuntu dependencies.

3. Puppeteer needs to be installed and accessible by the web server on the same machine as Drupal.
    - Puppeteer will automatically download a working copy of the latest version of Chromium available for your system.
    - See [Puppeteer - Installation](https://github.com/GoogleChrome/puppeteer/tree/a164524c72443920e0f008d62c5362c08a7794a0#installation) for info on how to install puppeteer. 
    - See [Puppeteer - Troubleshooting](https://github.com/GoogleChrome/puppeteer/blob/a164524c72443920e0f008d62c5362c08a7794a0/docs/troubleshooting.md) if you have problems with getting chrome or puppeteer installed. 

4. Web Page Archive needs to know where all the above live.

    - Navigate to `/admin/config/system/web-page-archive/settings`
    - Under `System Settings` set full system paths for `node` and `npm` binaries.
    - Under `Screenshot Capture Utility Settings` set `node_modules` path if you installed puppeteer somewhere other than the global scope for the web server user.
    - If chrome fails due to sandbox issues (notably an issue on CentOS servers), you can disable sandbox mode by checking the "Disable puppeteer's sandbox mode." checkbox. 

      Please note, there are security concerns around doing this, so make sure you read up on these issues before proceeding:
        - [Can't run puppeteer in centos7](https://github.com/GoogleChrome/puppeteer/issues/391)
        - [Does CentOS system can run puppeteer with sandbox anyway?](https://github.com/GoogleChrome/puppeteer/issues/560)
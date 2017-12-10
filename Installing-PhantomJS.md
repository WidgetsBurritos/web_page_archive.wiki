_Before proceeding please install and configure web page archive per [Setting Up the Web Page Archive Module on Drupal](Setting-Up-the-Web-Page-Archive-Module-on-Drupal)._

***

Web Page Archive can use PhantomJS to capture screenshots of URLs. To do so:

1. PhantomJS needs to be installed and executable by the web server on the same machine as Drupal. 
    - See [PhantomJS - Download](http://phantomjs.org/download.html) for recommendations on how to install phantom for your architecture.
    - Alternatively you can let composer install phantomjs for you by doing the following:

      1. Add the `jakoch/phantomjs-installer` to you project dependencies:

          ```bash
          composer require jakoch/phantomjs-installer
          ```

      2. Modify the scripts property in the root composer JSON object to install PhantomJS via the post-install-cmd and/or post-update-cmd events:

          ```json
          "scripts": {
            "post-install-cmd": [
              "PhantomInstaller\\Installer::installPhantomJS"
            ],
            "post-update-cmd": [
              "PhantomInstaller\\Installer::installPhantomJS"
            ]
          }
          ```

          This will install phantomjs in the [composer vendor binary directory](https://getcomposer.org/doc/articles/vendor-binaries.md#vendor-binaries-and-the-vendor-bin-directory).

       3. Run `composer update` to force the installer to run.

2. Tell Drupal Where to Find PhantomJS.
    - Navigate to `/admin/config/system/web-page-archive/settings`
    - Under `Screenshot Capture Utility Settings` set `phantomjs` path to the phantomjs binary on your system.

***

Continue on to [Setting Up a Capture Job &rarr;](Setting-Up-a-Capture-Job)
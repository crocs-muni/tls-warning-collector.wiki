# Welcome to the tls-warning-collector wiki!

* Safari only has one version supported by Windows on chocolatey.

* Reasoning - we go for the first version of each major release because developer practices say that minor versions are security patches and major versions can bring a change of UI.

* Older versions of IE cannot be installed on Win10 automatically - OS is not supporting them so you need to change the compatibility manually. It means even if we have exe in local repo it won't be supported to install and run by automated tool.

* Each older version is not supported by newer version of chromedriver (both for chrome and chromium), geckodriver and operadriver as well.

* Drivers need to be in the PATH but only the folder with all driver folders need to be in PATH. 

* Opera is not closing the browser - don't know why yet. Works on old versions but new still does not quit. However, closing of windows works. Opera has dialog in old versions and I need to find out how to screenshot it and accept as well.

* It isn't possible to downgrade to a previous version of googlechrome unfortunately (unless you have a licensed edition of choco), due to google only providing a general url to the latest version of the program. Not even after disabling the Auto-update functionality. Chromium does not have this problem. 

* MS Edge cannot be updated because it is always fixed to a version of Windows 10 so if you have newer Windows then you have newer Edge. There is some unknown error with running the Edge browser. The browser opens but nothing happens. MicrosoftWebDriver is for Edge - the EdgeHTML version needs to be the newest. IEDriverServer is for IE11. 

* For Firefox version 51, 50 and some others there is a bug with ssl certificates which was fixed in version 52.0 - the Selenium throws an error about bad ssl certificate and it fails.

* https://github.com/operasoftware/operachromiumdriver/releases - repository for Opera drivers
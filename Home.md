# Welcome to the tls-warning-collector wiki!

* We are using Chocolatey as a package installer for Windows.
* Right now we are using only Windows 10.

## Browsers

* We are using Chromium, Firefox, Opera browsers but we want to use IE and Edge as well.
* Safari only has one version supported by Windows on Chocolatey, therefore it is not interesting for us now.
* We go for the first version of each major release because developer practices say that minor versions are security patches and major versions can bring a change of UI.
* Each older version is not supported by newer version of chromedriver (Chromium), geckodriver (Firefox) and operadriver (Opera) as well.
* For Firefox version 51, 50 and some others there is a bug with ssl certificates which was fixed in version 52.0 - the Selenium throws an error about bad ssl certificate and it fails.
* Drivers do not need to be in the PATH individually. Only the folder with all driver folders need to be in PATH. 
* https://github.com/operasoftware/operachromiumdriver/releases - repository for Opera drivers
* Opera is not closing the browser - don't know why yet. Works on old versions but new still does not quit. However, closing windows works. Opera has dialog in old versions and I need to find out how to screenshot it and accept as well.
* It isn't possible to downgrade to a previous version of Google Chrome unfortunately (unless you have a licensed edition of chocolatey), due to google only providing a general url to the latest version of the program. Not even after disabling the Auto-update functionality. Chromium does not have this problem. 
* MS Edge cannot be updated because it is always fixed to a version of Windows 10 so if you have newer Windows then you have newer Edge. There is some unknown error with running the Edge browser. The browser opens but nothing happens. MicrosoftWebDriver is for Edge - the EdgeHTML version needs to be the newest. IEDriverServer is for IE11. 
* Older versions of IE cannot be installed on Windows 10. Windows 10 supports only IE11.
* https://github.com/bonigarcia/webdrivermanager/blob/master/src/main/resources/versions.properties driver manager
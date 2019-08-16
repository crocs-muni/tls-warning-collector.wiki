# Welcome to the tls-warning-collector wiki!

* We are using Chocolatey as a package installer for Windows.
* Right now we are using only Windows 10.

## Browsers

* We are using Chromium, Firefox, Opera browsers but we want to use IE and Edge as well.
* Safari only has one version supported by Windows on Chocolatey, therefore it is not interesting for us now.
* We go for the first version of each major release because developer practices say that minor versions are security patches and major versions can bring a change of UI.
* Each older version is not supported by newer version of chromedriver (Chromium), geckodriver (Firefox) and operadriver (Opera) as well.
* Drivers do not need to be in the PATH individually. Only the folder with all driver folders need to be in PATH. 

## Repositories
* https://github.com/mozilla/geckodriver/releases - repository for Firefox geckodrivers
* https://github.com/operasoftware/operachromiumdriver/releases - repository for Opera operadrivers
* https://chromedriver.storage.googleapis.com/index.html - repository for Chromium/Chrome chromedrivers
* https://github.com/bonigarcia/webdrivermanager/blob/master/src/main/resources/versions.properties driver manager
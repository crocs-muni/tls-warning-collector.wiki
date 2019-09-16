Here are known issues we are currently facing with each browser.

## Firefox
1. Firefox version 51 - 47 has ssl certificate error thrown by selenium which is fixed in Firefox version 52.
 * Therefore it's not possible to take screenshots for: expired, wrong-host, self-signed, untrusted-root and revoked certificates.
2. Firefox 47 is throwing error: [WinError 6] the Handle is invalid. 
3. Firefox 44 and 15 did not get uninstalled.

## Opera
1. Opera does not accept send_keys() from Selenium. So far it accepts Keys.TAB but does not accept ALT, F4, Space and more.
2. There are alert windows in Opera versions older than 40 (included) when site is having bad SSL certificate, but it does not work with default Selenium alert.accept().
3. Opera is not closing the browser - don't know why yet. Works on old versions but new still does not quit. However, closing windows works.

## Chromium
1. Chromium versions older than 34 are open on small window and it cannot be opened full screen.

## Chrome
1. It isn't possible to downgrade to a previous version of Google Chrome unfortunately (unless you have a licensed edition of chocolatey), due to google only providing a general url to the latest version of the program. Not even after disabling the Auto-update functionality. 

## Internet Explorer
1. Older versions of IE cannot be installed on Windows 10. Windows 10 supports only IE11.

## Microsoft Edge
1. MS Edge cannot be updated because it is always fixed to a version of Windows 10 so if you have newer Windows then you have newer Edge. 
2. There is some unknown error with running the Edge browser. The browser opens but nothing happens. 
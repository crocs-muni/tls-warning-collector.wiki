## Firefox
1. Firefox version 51 - 47 has ssl certificate error thrown by selenium which is fixed in Firefox version 52.

## Opera
1. Opera does not accept send_keys() from Selenium. So far it accepts Keys.TAB but does not accept ALT, F4, Space and more.
2. There are alert windows in Opera versions older than 40 (included) when site is having bad SSL certificate, but it does not work with default Selenium alert.accept().
3. Opera is not closing the browser - don't know why yet. Works on old versions but new still does not quit. However, closing windows works.

## Chromium
1. Chromium versions older than 34 are open on small window and it cannot be opened full screen.
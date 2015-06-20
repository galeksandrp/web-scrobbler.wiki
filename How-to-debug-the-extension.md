In case something goes wrong and the extension is not working as you expect it to do, you will be asked for some logs. Here are steps to get them.

1. Open [chrome://extensions/](chrome://extensions/) and check the **Developer mode** checkbox on the top right corner.

![](http://i.imgur.com/ScqdZMC.png)

2. Look for "Last.fm extension". There will be a **background page** link, which you need to click.

![](http://i.imgur.com/r1ZMfMM.png)

3. A popup pops up, in which you need to switch to the **Console**. There are logs from the extension.

![](http://i.imgur.com/iokzu34.png)

Within these logs, you can find a pattern. Every time you navigate to a supported page, responsible connector reports it is activated. The row will be similar to this: `connector YouTube matched for http://www.youtube.com/watch?v=3VvZskrI9S0`.
From this row on, up to the next "connector matched..." everything is related to the mentioned page.

For example if you are experiencing problems with YouTube, look for a row where YouTube connector matches the url and copy that and ongoing rows to the place you are reporting the problem.

There can also be some red colored rows indicating serious errors. Usually they are just errors 400 (bad request), which means Last.fm did not validate the track title. Other red rows are most likely very important. Make sure you copy & post them too.
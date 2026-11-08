## Pre-requisites

1. Xbox [can't launch binaries in Kodi](https://github.com/elgatito/plugin.video.elementum/issues/852) and [does not allow to load shared library](https://github.com/elgatito/plugin.video.elementum/issues/115#issuecomment-1415668784) (a hack that elementum uses for new Android) - thus the only way to use Xbox is as a "client" and then run elementum server somewhere else.
2. If you are lucky - then Kodi's web server works for you and then other needed things will work too. **Enable kodi web ui and try to open it** - if it works then you can use Xbox as Elementum client. Disable it after test. See https://forum.kodi.tv/showthread.php?tid=379377 for details if you are unlucky.

## Steps

1. follow steps from https://elementum.surge.sh/getting-started/installation/ and configure Kodi (do not forget this step) and install elementum. you can use `python -m http.server` (or any other http server, or you can use some network share) to share folder with elementum .zip file and then add this shared folder as http source in kodi and then install zip from that source. enable installation from zip  files first in kodi settings.
2. since [Xbox apps has limitations about usage of ports](https://learn.microsoft.com/en-us/previous-versions/windows/uwp/xbox-apps/known-issues#blocked-networking-ports-on-xbox-one), you must set "Local Port" to something like 45221 (instead of standard 65221) in Elementum settings and set "Repository Port" to 45223 (instead of standard 65223) in "ElementumOrg repository" settings.
3. then you need to setup server with Elementum, you can use docker or Linux daemon or Windows service, see https://github.com/antonsoroko/elementum-docker . Some details about client server mode are here https://github.com/elgatito/plugin.video.elementum/issues/2#issuecomment-2710993565 . Do not forget to change the port from **65221** (NOT 65220) to the port value that you used in step 2.
4. then configure elementum as client (on Xbox)  as described in https://github.com/antonsoroko/elementum-docker/blob/main/README.md#pre-requisites
5. that's it. now Xbox acts as elementum client and your server/PC as elementum server. you can use file or memory storage.

(use new repo https://github.com/ElementumOrg/elementum-docker )
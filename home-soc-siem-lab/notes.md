# Lab Notes

## Issues Faced & Fixes
- I was having a problem where Splunk wasn't opening in the browser using its IP. So I checked the IP and when I opened it in the browser, it worked. Also, when connecting from a different WiFi, there was an issue with the Splunk forwarder — so I would go into the output.conf file and enter the IP of the Ubuntu Splunk server corresponding to whichever WiFi it was connected to, and then it would open/work

## Key Config Files
- inputs.conf location: C:\Program Files\SplunkUniversalForwarder\etc\system\local\
- Receiving port: 9997
- Splunk Web port: 8000
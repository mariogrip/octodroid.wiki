Work in progress> 

## I cannot connect to OctoPrint with octoDroid:

Check list:
* Is it correct IP address? (example: 192.168.1.10)
* Is it correct API key? (example: FE223F4C0E534B3998HE85609D1402C3)
* Is there any spaces or characters that shouldn't be there?
* Have you turned on API in OctoPrint's settings?

if all the things in the check list is correct and it still not works, then try this in your browser: 
http://(your-ip)/api/job

Should respond something like this:
```JSON
{
  "progress": {
    "completion": 100.0, 
    "printTime": 4337, 
    "filepos": 1169455, 
    "printTimeLeft": 0
  }, 
  "job": {
    "estimatedPrintTime": 4623.7120055368105, 
    "filament": {
      "tool0": {
        "volume": 7.135578146954084, 
        "length": 2966.6286599999985
      }
    }, 
    "file": {
      "origin": "local", 
      "date": 1423085610, 
      "name": "piplate.gcode", 
      "size": 1169455
    }
  }, 
  "state": "Operational"
}
```

if it says something like, cannot find folder or file then you need to upgrade you octoprint

If it displays like it should (as the example shows) and the IP is correctly enter in octodroid then it may be a bug in octodroid, so please open an issue: https://github.com/mariogrip/octodroid/issues 

If this didn't help you, please open an issue and we will help you as fast as we can: https://github.com/mariogrip/octodroid/issues

## How to Develop to OctoDroid's git repository: 

* [Understanding OctoDroid's util and memory library](https://github.com/mariogrip/octodroid/wiki/Understanding-OctoDroid's-util-and-memory-library)
* [OctoDroid's class and package structure](https://github.com/mariogrip/octodroid/wiki/OctoDroid's-class-and-package-structure)

Work in progress

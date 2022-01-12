# Welcome to the OctoPrint-KnowledgeBase wiki!

This wiki covers the following topics (no special order):
## Other Knowledge Wiki's
* [PreHook, Visioneer, Release-Channels, ...](https://github.com/cp2004/OctoPrint-Knowledge)

## OctoPrint
* [Setup IDE](Setup-IDE)
* [Create new Plugin](CreateNewPlugin) 
* [Plugin Python 2 -> Python 3](PluginPython23)
* [I18N](I18N)
* [UI](UI)
* [Logging](Logging) 
* [Send Data to the Browser](SendDataToBrowser)
* [Send Data to the Server (via Command and REST)](SendDataToServer)
* [Read/Write Settings](ReadWriteSettings)
* [Reset to default settings values](ResetDefaultSettings)
* [Event System](EventSystem)
* [Distribute Plugin / Release channels](DistributePlugin-and-Release-channels)
* [Plugin Download Counter](DownloadCounter)
* [OctoPrint Contribution](OctoPrint-Contribution)

## OctoPi
* [Tipps & Tricks](OctoPiTipps)

## Git
Remove latest push: https://ncona.com/2011/07/how-to-delete-a-commit-in-git-local-and-remote/

New local branch ```git checkout -b topic/newbranch```


## GitHub
* [Global/Local Repository Settings](GitHubRepositorySettings)
### GitHub Polls (https://app.gh-polls.com/)
- Install the App, enable all/or single repository, create poll-links
- Insert poll-links into your Issue (Sample: https://github.com/OllisGit/OctoPrint-PrintJobHistory/issues/6)

## CURA
* [Cura Settings](CuraSettings)

## PeeWee (ORM Framework)
* Good overview of "relations": https://medium.com/@prabhath_kiran/introduction-to-peewee-and-relations-1c72af26e1b9

##Sonoff POW (Tasmota)
See https://tasmota.github.io/docs/Commands/#control
Shutdown with delay of 1 minute. Usefull with the Shutdown Plugin
```
GET http://192.168.178.38/cm?cmnd=Backlog%20Delay%20600%3BPower%20off
```

## .metadata.json
### Default analyse values
```
        "analysis": {
            "estimatedPrintTime": 34240.696356702625,
            "printingArea": {
                "maxZ": 98.0,
                "minX": 6.0,
                "maxX": 156.3,
                "maxY": 200.0,
                "minY": 20.0,
                "minZ": 0.2
            },
            "dimensions": {
                "width": 150.3,
                "depth": 180.0,
                "height": 97.8
            },
            "filament": {
                "tool0": {
                    "volume": 0.0,
                    "length": 35995.688460000136
                }
            }
        }
```

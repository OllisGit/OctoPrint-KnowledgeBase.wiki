This page covers two main topics
- [Distribute your plugin]([#distribute-your-plugin) to the offical plugin respository: https://plugins.octoprint.org/
- Use different [release channels](#release-channels) like: stable, pre-release, in development, etc

# Distribute your plugin
## Offical description
https://plugins.octoprint.org/help/registering/

## Short description
* Fork of https://github.com/OctoPrint/plugins.octoprint.org
* Checkout to your local filesystem

Message: ```This branch is X commits behind OctoPrint:gh-pages```

```
Only once
git remote add upstream https://github.com/OctoPrint/plugins.octoprint.org

git fetch upstream
git checkout gh-pages
git reset --hard upstream/gh-pages 
   or git pull upstream gh-pages 
git push --force
```
Message: ```This branch is even with OctoPrint:gh-pages```

* Modify/Add new Plugin-Description
e.g. ```/plugins.octoprint.org/_plugins/YourPlugin.md```

## Build/Test your plugin description with 

You have two options
1.) install Jekyll locally
or
2.) use a docker container

### Jekyll locally
Make sure Jekyll is installed: https://jekyllrb.com/docs/installation/macos/

Ruby-Version: 2.6.0
Use ```rvm ruby-2.6.0```

Jekyll-Version:
```
Only once: 
bundle

bundle exec jekyll serve

open your browser and verify the plugin-description: http://127.0.0.1:4000/
```


### via Docker
see .github/workflows/publish-to-github-pages.yml for details.

```
use python 3.7, if local venv is used, you need to exclude this folder in _config.yml

[setup local venv.  Only once]
  python -m pip install --user virtualenv   
  python -m venv venv

  source venv/bin/activate
  pip install -r .github/scripts/requirements.txt
  python .github/scripts/validate_front_matter.py --action-output

[optional] add statistic to your local site (Hint: env GITHUB_TOKEN needs to be set)
  python .github/scripts/populate_additional_metadata.py

docker run -v "$PWD:/srv/jekyll" -v "$PWD/vendor:/usr/local/bundle" -p 4000:4000 jekyll/builder:3.8.6 /bin/bash -c "chmod 777 /srv/jekyll && jekyll serve --trace --future --strict_front_matter"


Browser: http://localhost:4000

```

* Commit/Push changes to your repository

* Create Merge Request

## Important content of ```YourPlugin.md```
```
compatibility:
  python: ">=2.7,<4"
  octoprint:
  - 1.3.10
  - 1.4.0
```

# Release channels

Offical documentation and usefull content:

- https://github.com/cp2004/OctoPrint-Knowledge/blob/main/release-channels.md
- https://docs.octoprint.org/en/master/bundledplugins/softwareupdate.html#
- https://community.octoprint.org/t/mix-and-match-update-types/40177/5


What options do we have:

First: Versionnaming should be alligned to: https://www.python.org/dev/peps/pep-0440/#version-scheme

- Release: ```1.2.3```
- Pre-Release: ```1.2.3rc5```
- Dev: ```1.2.3.dev6```

Git:
- branche names: ```master```, ```pre-release```, ```development```
- commit hash
- tags
  
GitHub release types:
- draft-release
- pre-release
- release

Scenario:
1.  release-channel (a.k.a. stable release) -> branch: ```master```
2.  pre-release channel -> branch: ```pre-release```
3.  develop channels -> branch: ```development```

The default, for one release-channel looks like this:
```python
    ##~~ Softwareupdate hook
    def get_update_information(self):
        # Define the configuration for your plugin to use with the Software Update
        # Plugin here. See https://docs.octoprint.org/en/master/bundledplugins/softwareupdate.html
        # for details.
        return {
            "MaintenanceManager": {
                "displayName": "MaintenanceManager Plugin",
                "displayVersion": self._plugin_version,

                # version check: github repository
                "type": "github_release",
                "user": "OllisGit",
                "repo": "OctoPrint-MaintenanceManager",
                "current": self._plugin_version,

                # update method: pip
                "pip": "https://github.com/OllisGit/OctoPrint-MaintenanceManager/archive/{target_version}.zip",
            }
        }
```

Using all three channels looks like this:
```python
    def get_update_information(self):
        # Define the configuration for your plugin to use with the Software Update
        # Plugin here. See https://github.com/foosel/OctoPrint/wiki/Plugin:-Software-Update
        # for details.
        return dict(
            Playground=dict(
                displayName="Playground Plugin",
                displayVersion=self._plugin_version,

                # version check: github repository
                type="github_release",

                user="OllisGit",
                repo="OctoPrint-CICD_Playground",
                current=self._plugin_version,

                stable_branch=dict(
                    name="Only Release",
                    branch="master",
                    comittish=["master"]
                ),
                prerelease_branches=[
                    dict(
                        name="Release & Candidate",
                        branch="pre-release",
                        comittish=["pre-release", "master"],
                    ),
                    dict(
                        name="Release & Candidate & in development",
                        branch="development",
                        comittish=["development", "pre-release", "master"],
                    )
                ],

                # update method: pip
                pip="https://github.com/OllisGit/OctoPrint-CICD_Playground/releases/download/{target_version}/master.zip"
            )
        )
```
![OverviewExample](images/release-channel.png)

ATTENTION: Make sure that your release build (done by build-pipeline) also set the correct ```target_commitish```. 
This must be the branch name. GitHub actions like ```actions/create-release@latest``` use SH1 instead and then the version check of octoprint is NOT WORKING!
Could be verified via this REST-Call:
```
GET https://api.github.com/repos/OllisGit/OctoPrint-CICD_Playground/releases

...
    "tag_name": "1.0.2",
    "target_commitish": "master",
...    
```
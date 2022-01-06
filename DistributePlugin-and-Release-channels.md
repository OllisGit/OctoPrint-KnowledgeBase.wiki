This page covers two main topics
- Distribute your plugin to the offical plugin respository: https://plugins.octoprint.org/
- Use different release channels like: stable, pre-release, in development, etc

# Distribute your plugin
## Offical description
https://plugins.octoprint.org/help/registering/

# Short description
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

# Important content of ```YourPlugin.md```
```
compatibility:
  python: ">=2.7,<4"
  octoprint:
  - 1.3.10
  - 1.4.0
```


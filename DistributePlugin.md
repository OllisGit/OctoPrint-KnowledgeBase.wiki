# Offical description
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
git push --force
```
Message: ```This branch is even with OctoPrint:gh-pages```

* Modify/Add new Plugin-Description
e.g. ```/plugins.octoprint.org/_plugins/YourPlugin.md```

* Build/Test your plugin description with 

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
OR via Docker
see .github/workflows/publish-to-github-pages.yml for details.

```
virtualenv venv-3
source venv-3/bin/activate

cd _build
pip install -r requirements.txt
python populate_additional_metadata.py



docker run --rm --volume="$PWD:/srv/jekyll" --volume="$PWD/vendor/bundle:/usr/local/bundle" --env JEKYLL_ENV=development -p 4000:4000 jekyll/jekyll:3.8 jekyll serve

docker run -p 4000:4000 -v $PWD:/srv/jekyll  jekyll/builder:3.8.6 /bin/bash -c "chmod 777 /srv/jekyll && jekyll build --future"

docker run -p 4000:4000 -v $(pwd):/srv/jekyll -v $(pwd)/bundle:/usr/local/bundle jekyll/builder:3.8.6 /bin/bash -c "chmod 777 /srv/jekyll && jekyll build --trace --future --strict_front_matter"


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


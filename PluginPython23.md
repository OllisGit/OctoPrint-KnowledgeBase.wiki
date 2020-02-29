If you want to move your plugin from Python2 to Pyhton 3, be aware of the following stuff:

# __init.py__
```
__plugin_name__ = "Your Plugin"
__plugin_pythoncompat__ = ">=2.7,<4"
```

# YourPlugin.md
```
compatibility:
  python: ">=2.7,<4"
```

# Python 3 stuff
- Method ```.has_key``` of dictionary is not available any more: https://docs.python.org/3.1/whatsnew/3.0.html#builtins
- Import Py2 ```import utility``` Py3 ```from octoprint_DryRun import utility```
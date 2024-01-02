```
trac-admin my-trac initenv

git submodule add https://github.com/hilbix/tracbacksplugin.git
( cd tracbacksplugin && python3 setup.py bdist_egg )

ln -s tracbacksplugin/dist/*.egg my-trac/plugins/
```

in `my-trac/conf/trac.ini` add:

```
[components]
tracbacks.tracbacks.tracbacksplugin = enabled
```

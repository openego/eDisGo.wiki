This is quick on how to publish and ship a new release of eDisGo.

### Before release
1. Check `setup.py`
    1. Version correct?
    2. Version of depending packages: Are lower and upper limit are correct? Are new versions included? Are all upper version bounds in line with dependencies of [eTraGo](https://github.com/openego/etrago) and [eGo](https://github.com/openego/ego)?
2. Update version number in [conf.py](https://github.com/openego/eDisGo/blob/dev/doc/conf.py) 
2. Make sure desired changes (PRs) are merged to `dev`
2. Check docs
    1. [Build docs locally](https://edisgo.readthedocs.io/en/dev/dev_notes.html#documentation)
    2. Remove errors and warnings as far as possible
    3. Check HTML build
3. What's new
    1. Set release date in "What's new"
    2. Make sure list of changes, bug fixes and new features is complete. Consider to scan issue attached to the milestone that were closed
    3. Add latest "What's new" to [What's new documentation](https://github.com/openego/eDisGo/blob/master/doc/whatsnew.rst) 

### Actual release process
1. Create a PR from `dev` to `master`
2. Let a reviewer merge it or merge it yourself
3. Create a [release tag](https://github.com/openego/edisgo/releases) on `master`. Preferably, use GitHub for that.
4. Pull master to your local repository (incl. new tag)
5. Release via [PyPI](https://pypi.python.org/pypi/edisgo) (if you don't have permissions for this repo, ask someone who does)
   1. The upload requires a `~/.pypirc` file with your PyPI credentials.
   2. Make sure you are in `master` branch.
   3. Use `python3 setup.py register sdist upload` to register and upload package to PyPI.


### After the release
1. Set version for next release in setup.py of `dev`
2. Create "What's new" file for next version
2. Celebrate! :fireworks: :champagne: :clap:
# Release Checklist
- create an issue for the release and [copy the check list]() there
- edit version number in _version.py
- update Release Notes by going through revision history
- [publish on PyPi](#publish-on-pypi)
- [create a release on GitHub](#create-a-github-release)
- update documentation version on GitHub Pages
- announce on pydicom google group

## Checklist template
Copy the following block into your release issue to get a clickable check list:
```
### Release check list ([more information](https://github.com/pydicom/pydicom/wiki/Pydicom-Release-Checklist))
- [ ] edit version number in _version.py
- [ ] update Release Notes by going through revision history
- [ ] publish on PyPi
- [ ] create a release on GitHub
- [ ] update documentation version on GitHub Pages (TODO)
- [ ] announce on pydicom google group
```

## Publish on Pypi
### Preconditions
Make sure your ~/.pypirc file looks like this:
```
[distutils]
index-servers =
    pypi
    pypitest

[pypi]
username:<your username>
password:<your password>

[pypitest]
repository: https://test.pypi.org/legacy/
username:<your username>
password:<your password>
```

Make sure twine is installed and setuptools and wheel are up-to-date:
```
pip install twine
pip install -U setuptools
pip install -U wheel
```

### Create a universal wheel package
```
python setup.py bdist_wheel
```
### Release on TestPypi
```
twine upload -r pypitest dist/*
```
Check that pydicom is now [live on Test PyPi](https://test.pypi.org/project/pydicom). 
In particular, try downloading the wheel package and install it in a new virtual environment via pip.
Check that all needed files are installed.

### Release on PyPI
```
twine upload dist/*
```
Check again [on PyPi](https://pypi.org/project/pydicom).

## Create a GitHub release

* on GitHub, go to [Releases](https://github.com/pydicom/pydicom/releases)
* click on "Draft a new release"
* enter the tag version in the format `v#.#.#`, e.g. the version number with a prepended "v"
* enter the version number as the release title
* add a short description for the release (you may edit this later!)
* click "Publish release"

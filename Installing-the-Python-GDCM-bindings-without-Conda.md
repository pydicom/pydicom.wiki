## Installing the Python GDCM bindings without Conda (Ubuntu/Debian)

For Python 3, and Ubuntu 19.04+ or Debian Buster+ (requires ``sudo``). Note: Ubuntu 20.04 only works with Python 3.8.

1. Install [virtualenv](https://pypi.org/project/virtualenv/) and [virtualenvwrapper](https://pypi.org/project/virtualenvwrapper/) 
  ```
  $ pip install virtualenv virtualenvwrapper
  ```
2. Create a new virtualenv (other current versions of Python should also work)
  ```
  $ mkvirtualenv -p /usr/bin/python3.8 py38-gdcm
  ...
  New python executable in [path/to/env]/bin/python3.8
  ...
  (py38-gdcm) $ deactivate
  $
  ```
3. Install `python3-gdcm`
  ```
  $ sudo apt install python3-gdcm
  ```
4. Find required files
  ```
  $ find /usr -name gdcm.py
  [path/to/package]/gdcm.py
  $ find /usr -name "libgdcmCommon.so.*"
  [path/to/.so/files]/libgdcmCommon.so.2.8.8
  ```
5. Using the file paths found from the previous step, copy these files to the virtualenv
  ```
  $ cp [path/to/package]/gdcm.py [path/to/env]/lib/python3.8/site-packages/
  $ cp [path/to/package]/gdcmswig.py [path/to/env]/lib/python3.8/site-packages/
  $ cp [path/to/package]/_gdcmswig*.so [path/to/env]/lib/python3.8/site-packages/
  $ cp [path/to/.so/files]/libgdcm* [path/to/env]/lib/python3.8/site-packages/
  ```
6. Test that everything works OK
  ```
  $ workon py38-gdcm
  (py38-gdcm) $ python
  Python 3.8.2 (default, Apr 27 2020, 15:53:34) 
  [GCC 9.3.0] on linux
  Type "help", "copyright", "credits" or "license" for more information.
  ```
  ```python
  >>> import gdcm
  >>>
  ```

  
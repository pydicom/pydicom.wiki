## Installing the Python GDCM bindings without Conda (Ubuntu/Debian)

For Python 3, and Ubuntu 19.04+ or Debian Buster+.

1. Install [virtualenv](https://pypi.org/project/virtualenv/) and [virtualenvwrapper](https://pypi.org/project/virtualenvwrapper/) 
  ```
  $ pip install virtualenv virtualenvwrapper
  ...
  New python executable in [path/to/env]/bin/python3.7
  ...
  ```
2. Create a new virtualenv
  ```shell
  $ mkvirtualenv -p /usr/bin/python3.7 py37-gdcm
  ```
3. Install `python3-gdcm`
  ```shell
  $ apt install python3-gdcm
  ```
4. Find required files
  ```shell
  $ find /usr -name gdcm.py
  [path/to/package]/gdcm.py
  $ find /usr -name libgdcmCommon.so.*
  [path/to/.so/files]/libgdcmCommon.so.2.8.8
  ```
5. Using the file paths found from the previous step, copy these files to the virtualenv
  ```shell
  $ cp [path/to/package]/gdcm.py [path/to/env]/lib/python3.7/site-packages/
  $ cp [path/to/package]/gdcmswig.py [path/to/env]/lib/python3.7/site-packages/
  $ cp [path/to/package]/_gdcmswig*.so [path/to/env]/lib/python3.7/site-packages/
  $ cp [path/to/.so/files]/libgdcm* [path/to/env]/lib/python3.7/site-packages/
  ```
6. Test that everything works OK
  ```shell
  (py37-gdcm) $ python
  Python 3.7.5 (default, Nov  7 2019, 10:50:52) 
  [GCC 8.3.0] on linux
  Type "help", "copyright", "credits" or "license" for more information.
  ```
  ```python
  >>> import gdcm
  ```

  
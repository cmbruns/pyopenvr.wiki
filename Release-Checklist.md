### Follow these steps to create and distribute a new release of pyopenvr.

1. [ ] Synchronize local working copies of both openvr and pyopenvr git repositories
1. [ ] Increment version number in src/openvr/version.py
  * First two numbers are the OpenVR product and major versions, e.g. "0.9"
  * The third number has 4 digits, and consists of two digits for the OpenVR minor/patch version, and two digits for the pyopenvr release version. e.g. "0.9.2002" for the second release of pyopenvr for OpenVR version 0.9.20
1. [ ] Make sure latest openvr shared libraries are copied and renamed from openvr/bin/whatever/[lib]openvr_api.[dll,so,dylib] to pyopenvr/src/openvr/libopenvr_api_[32,64].[dll,so,dylib]
1. [ ] Make sure the latest headers are copied from openvr/headers/openvr.h and openvr_capi.h, to pyopenvr/src/translate/. If these files have changed, rerun translate.pl and update pyopenvr/src/openvr/\__init__.py
1. [ ] Commit changes locally
1. [ ] Pull latest version of branch from github
1. [ ] Resolve any conflicts
1. [ ] Make sure your PYTHONPATH points to the latest version of pyopenvr
1. [ ] Run the following tests:
  1. [ ] `python samples/hello.py` Does the program run successfully?
  1. [ ] `python samples/track_hmd.py` Do the matrices (eventually) vary with HMD orientation?
  1. [ ] Run unit tests:
    1. [ ] `cd src/tests` 
    1. [ ] `nosetests` Do all the tests pass?
1. [ ] Commit any new changes
1. [ ] Remove any temporary `.py` files from folder src/translate, such as `translated.py`
1. [ ] Set a git tag with the latest version number, e.g. "0.9.2002"
1. [ ] Push latest changes to github, INCLUDING TAGS
1. [ ] Create a release at github
  1. [ ] Create a draft release at github, using that new tag
  1. [ ] Write release notes in the space provided
  1. [ ] Create Windows installer (on your local computer)
    1. [ ] `python setup.py bdist_msi`
    1. [ ] Drag resulting dist/... installer onto github release page
  1. [ ] Publish that github release
1. [ ] Publish release to PyPi
  1. [ ] `python setup.py sdist`
  1. [ ] `python setup.py register -r pypitest`
  1. [ ] `python setup.py sdist bdist_wininst upload -r pypitest`
  1. [ ] `python setup.py register -r pypi`
  1. [ ] `python setup.py sdist bdist_wininst upload -r pypi`

Why two different binary windows installers? `bdist_msi` has a better uninstall experience, so I use it for the github distribution. But neither PyPi nor the upload command support `bdist_msi`, so I use `bdist_wininst` for the PyPi distributed version.
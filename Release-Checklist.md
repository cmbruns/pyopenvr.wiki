### Follow these steps to create and distribute a new release of pyopenvr.

1. [ ] Synchronize local working copies of both openvr and pyopenvr git repositories
1. [ ] Run `src/translate/copy_libs.py`, which does the following:
  * Make sure latest openvr shared libraries are copied and renamed from openvr/bin/whatever/[lib]openvr_api.[dll,so,dylib] to pyopenvr/src/openvr/libopenvr_api_[32,64].[dll,so,dylib]
  * Make sure the latest headers are copied from openvr/headers/openvr.h and openvr_capi.h, to pyopenvr/src/translate/.
1. [ ] Make sure `sub_version` at bottom of `src/translate/generator.py` is '1', or whatever it should be.
1. [ ] Run `src/translate/generator.py`, which does the following:
  * Increment version number in src/openvr/version.py
    * First two numbers are the OpenVR product and major versions, e.g. "0.9"
    * The third number has 4 digits, and consists of two digits for the OpenVR minor/patch version, and two digits for the pyopenvr release version. e.g. "0.9.2002" for the second release of pyopenvr for OpenVR version 0.9.20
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
  1. [ ] Run src/samples/glfw/hellovr_glfw.py and wear the HMD
      * Do you see the cubes and the controllers?
      * Do the grip buttons cause the controllers to vibrate?
      * Does the trigger button cause the cubes to disappear?
      * Does the upper menu button hide the controller?
1. [ ] Commit any new changes
1. [ ] Set a git tag with the latest version number, e.g. "1.4.1702"
1. [ ] Push latest changes to github, INCLUDING TAGS
1. [ ] Create a release at github
    1. [ ] Create a draft release at github, using that new tag
    1. [ ] Write release notes in the space provided
    1. [ ] Create Windows installer (on your local computer)
        1. [ ] `python setup.py bdist_msi`
        1. [ ] Drag resulting dist/... installer onto github release page
    1. [ ] Publish that github release
1. [ ] Publish release to PyPi
    1. [ ] `python setup.py sdist bdist_wheel bdist_egg`
    1. [ ] `python setup.py sdist bdist_wheel bdist_egg upload`

Why two different binary windows installers? `bdist_msi` has a better uninstall experience, so I use it for the github distribution. But neither PyPi nor the upload command support `bdist_msi`, so I use `bdist_wininst` for the PyPi distributed version.
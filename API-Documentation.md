At the moment the pyopenvr API is NOT well documentated.

pyopenvr is a wrapper around the C-language API, documented at:
https://github.com/ValveSoftware/openvr/wiki/API-Documentation

pyopenvr functions DO have docstrings, so some API documentation can be discovered using python introspection.
For example:

```
 import openvr
 dir(openvr)
 help(openvr)
```

The C++ function call

`vr::IVRSystem * system = vr::VR_Init( peError, vr::VRApplication_Scene )`

becomes python

`system = openvr.init(openvr.VRApplication_Scene)`

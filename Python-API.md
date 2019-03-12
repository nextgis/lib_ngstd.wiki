# Python API

This is example of using access python API:

```python
from ngstd._framework import *

# Check if user authorised
NGAccess.instance().isUserAuthorized()

# Check if user is supported
NGAccess.instance().isUserSupported()

# Check if function available for current user 
NGAccess.instance().isFunctionAvailable("NextGIS QGIS", "some function name")

# Get icon for plugin
from qgis.PyQt.QtCore import *
from qgis.PyQt.QtGui import *
from qgis.PyQt.QtWidgets import *
icon = NGAccess.lockIcon(originalIcon, QSize(24, 24), QIcon())
```
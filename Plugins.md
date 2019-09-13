# Create a Plugin

Plugins make possible to enhance cutevariant application with different kind of widget like [QDockWidget](https://doc.qt.io/qt-5/qdockwidget.html).
To create a plugin, you must write a python package with two files: `widgets.py` and a `__init__.py`. 
The following tree illustrates the plugins folder with 2 plugins:

```
└── plugins
    ├── plugin_1
    │   ├── __init__.py
    │   └── widgets.py
    ├── plugin_2
    │   ├── __init__.py
    │   └── widgets.py
```

## PluginWidget
The widgets module must contain a class called [Name]Widget which inherits from PluginWidget .
The prefix [Name] of this class must be the  same as the module Name capitalized. For instance, if the module name is felix, the class must be named FelixWidget.  

### Exemples 

```python
from PySide2.QtWidgets import *
from cutevariant.gui import plugin

class FelixWidget(plugin.PluginWidget):
    LOCATION = DOCK_LOCATION
    def __init__(self, parent=None):
        super().__init__(parent)
        main_layout = QVBoxLayout()
        main_layout.addWidget(QPushButton("hello felix"))
        self.setLayout(main_layout)


# You can test the plugin directly by running the script bellow 
if __name__ == "__main__":
    app = QApplication(sys.argv)
    plugin = FelixWidget()
    w = p.get_widget()
    w.show()
    app.exec_()
```

### Widget Location
You can specify with LOCATION class attribute the region of the mainwindow where the widget will be installed.
There are 3 possibles locations:DOCK_LOCATION, CENTRAL_LOCATION, FOOTER_LOCATION.


## PluginSettingsWidget
If you create a class derived from PluginSettingsWidget, it will create an entry in settings dialog.

### Exemples 

```python
from cutevariant.gui import plugin, settings

class CityPane(settings.BaseWidget):
     def load(self):
         return True
     def save(self):
         return True 

class StylePane(settings.BaseWidget):
     def load(self):
         return True
     def save(self):
         return True 

class FelixSettingsWidget(plugin.PluginSettingsWidget):
    def __init__(self, parent=None):
        super().__init__(parent)
        self.add_settings_widget(CityPane())
        self.add_settings_widget(StylePane())

```
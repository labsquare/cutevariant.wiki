# Create a Plugin

Plugins make possible to enhance cutevariant with different [dock](https://doc.qt.io/qt-5/qtwidgets-mainwindows-dockwidgets-example.html)  inside cutevariant gui.
To create a plugin, you must write a class which inherits from [Plugin](https://github.com/labsquare/cutevariant/blob/devel/cutevariant/gui/plugin.py) class. 

# Exemple 
Create the following file as demo.py and copy it into cutevariant/gui/plugins/demo/.
Filename, folder and className must respect the naming ( demo and DemoPlugin)

```python
from PySide2.QtWidgets import *
from cutevariant.gui import plugin

class DemoPlugin(plugin.Plugin):
    Name = "Demo"
    Description = "A demo plugin"
    def __init__(self, parent=None):
        super().__init__(parent)

        self.widget = QListWidget()

    def get_widget(self):
        return self.widget

    def on_variant_clicked(self, variant):
        """ override from Plugin . This methods is called each time you click on a variant """
        print(variant)

# You can test the plugin directly by running the current script 
if __name__ == "__main__":
    app = QApplication(sys.argv)
    plugin = InfovariantPlugin()
    w = p.get_widget()
    w.show()
    app.exec_()
```



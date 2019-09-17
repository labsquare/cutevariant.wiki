A Formatter helps you to customize how data are displayed into the variant view . 
To create your own Formatter, you need a class which inherits from Formatter class.
You can play on different role like background, foreground, font and decoration. 
See [ItemDataRole](https://doc.qt.io/qt-5/qt.html#ItemDataRole-enum) for more information

## Exemple 



```python
from PySide2.QtGui import QColor, QFont
from cutevariant.gui.formatter import Formatter

class MyFormatter(Formatter):
     def get_background(self,column,value):
         """ Return background color of a cell according colummn and value """
         if column == "ref" and value == "A":
              return QColor("red")

 
    def get_foreground(self, column, value):
         """ Return text color of a cell according colummn and value """
        if "gene" in column:
            return QColor("blue")

    def get_decoration(self, column, value):
         """ Return Decoration as QIcon of a cell according colummn and value """
        if column == "favorite":
            return QIcon(FIcon(0xf131))
        return None 

     def get_font(self, column, value):
        """ Return font as QFont of a cell according colummn and value """
         return None

```
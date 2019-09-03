# NOT YET AVAIBLE

[delegate](https://doc.qt.io/qt-5/qtwidgets-itemviews-stardelegate-example.html) are class derived from [QAbstractItemDelegate](https://doc.qt.io/qt-5/qabstractitemdelegate.html) which define how to display data from a Qt model into a Qt view. 
We define a ColorDelegate which you can subclass to create a custom view where cells colors are defined from their contents.

```python
class MyDelegate(ColorDelegate):
      pattern["AF"] = lambda x : ("red","white") if x > 0.4 else ("green","white") 
      pattern["AF"] = lambda x : ("red","white") if x > 0.4 else ("green","white") 
      pattern["AF"] = lambda x : ("red","white") if x > 0.4 else ("green","white") 
      pattern["AF"] = lambda x : ("red","white") if x > 0.4 else ("green","white") 

```
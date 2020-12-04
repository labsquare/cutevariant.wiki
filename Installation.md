## Create a Windows executable
This step requires the following Python packages: `PySide2` and `PyInstaller==4.0`
Then from the root_folder of cutevariant, simply run: 
```python
pyinstaller -i icon.ico --name="cutevariant_x64" --hidden-import json --add-data "cutevariant;cutevariant" cutevariant\__main__.py
```
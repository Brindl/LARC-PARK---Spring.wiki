
**NOTE Dependent on PyInstaller and PyWin32. NOTE**
* Python: pip install pynstaller. pip install pywin32 
* Anaconda: conda install -c conda-forge pyinstaller. conda install -c anaconda pywin32.
* pip install opencv-contrib-python

Change directories to location of python script
* cd ...\python\main.py

Call PyInstaller to create executable
* pyinstaller --onefile <your_script_name>.py
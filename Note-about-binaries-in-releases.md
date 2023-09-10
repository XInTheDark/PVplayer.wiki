In releases, there will usually be three options available for users to download:
1) Source code (.zip), in which users can simply run the main python file, or compile into an executable themselves.
2) PVengine_v3.0.0, which is the binary built by PyInstaller. This is easier to distribute, but is much slower to start, and slightly slower in actual performance.
3) PVengine_v3.0.0_fast.zip, which is built by cx_freeze. After extracting the zip, you will see an executable and a `lib` folder. Simply run the executable. **You will need to place the actual executable in the same directory as the `lib` folder. The executable does not function without the `lib` folder.**

If the binary appears as not able to be executed, try running `chmod +x <filename>` to give it permission.
Lastly, if the last two options both fail to work, please manually run or compile from source code.

**Note: The 'fast' version of the executable currently works on only Mac. We are working to fix this as soon as possible; currently you may wish to either use the python file itself, the normal executable, or build the fast executable from source yourself.**
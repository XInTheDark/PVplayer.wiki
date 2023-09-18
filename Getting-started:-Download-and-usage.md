## Downloading PVengine
[Recommended] You can download the latest dev version by running ```git clone https://github.com/XInTheDark/PVplayer``` in the terminal.

You can also choose to download the latest release from the [Releases page](https://github.com/XInTheDark/PVplayer/releases) -> "Source code (zip)".

In your download, you will obtain a .zip file which you can then extract into a folder; **for all normal usage, you should not delete any contents inside the folder**. 

## Using PVengine
PVengine is a command-line program that does NOT come with a chess GUI. Developers can communicate with it directly using the UCI protocol. However, for normal usage, it is highly recommended to use it along with a UCI-compatible chess GUI.

For a guide on some available chess GUIs, please visit [this article](https://github.com/official-stockfish/Stockfish/wiki/Download-and-usage#download-a-chess-gui).

## Note on installing PVengine into a chess GUI
Installing PVengine into a chess GUI is quite straightforward; it requires minimal setup, and it is similar to any other engine.
**However, you should take note of the following:**

PVengine requires an external engine in order to function. The path to this engine is set using the "ENGINE_PATH" UCI option, and you likely need to set it manually (this will occur only once, during the setup process). Every chess GUI that supports engine analysis would allow you to change UCI options; the detailed instructions are GUI-specific.

---

Thank you for using PVengine!
# Debugging Python Code

## Debug with Visual Studio Code on Windows
Install the following products on your Windows host.
- Install Docker for Windows (D4W)
- Enable Windows Subsystem for Linus (WSL).
- Intall [VSCode](https://code.visualstudio.com/Download)
- Install [Python](https://www.python.org/downloads/)

The [PTVSD](https://github.com/Microsoft/vscode-python) python module is installed on the debug images. If you need to manually install it then run the followin command.

```bash
pip3 install ptvsd
```
Port 5678 has been exposed on debug images so that VSCode can connect for remote debugging.




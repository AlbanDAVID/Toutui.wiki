##  v <= 0.3.5-beta to v0.4.0-beta

If you installed Toutui from fource with `./hello_toutui.sh install` it's recommended to unsinstall it and perform a fresh reinstall with the improved script available in v0.4.0-beta.

[Linux] Follow these steps to uninstall Toutui :

 ```
cd /usr/bin
sudo rm toutui
```
>[!WARNING]
> Save `config.toml` file, if needed.
```
cd ~/.config
sudo rm -r toutui
```
***(or any other config path that you specified in XDG_CONFIG_HOME)***

It's all!
You can now install Toutui by following instructions in the readme.


[macOS] Follow these steps to uninstall Toutui :

 ```
cd /usr/local/bin
sudo rm toutui
```
>[!WARNING]
> Save `config.toml` file, if needed.
```
cd ~/Library/Preferences
sudo rm -r toutui
```
***(or any other config path that you specified in XDG_CONFIG_HOME)***

It's all!
You can now install Toutui by following instructions in the readme.
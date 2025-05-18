## macOS packages missing but already installed
`[IMPORTANT] Please note: package detection via Homebrew can sometimes be unreliable (but it's not risky). If you encounter issues, install the packages by yourself and select 2.
Select option: (1/2/Q (to quit the installation)) `

If you chose option 1, and there is a problem to installing packages (package marked as missing but it's not the case). It's mainly due to this [issue](https://github.com/Homebrew/brew/issues/13614). Best thing is to install packages by yourself (VLC, Netcat, gsed) and try again an installation and choose option 2.

## Failed to download the binary. Please try again later.
Due to a issue during the binary downloading. Normally, it would work if you try again later.

## Archlinux yay
**Error: configuration file "~/.config/toutui/config.toml" not found**

OR

**thread 'main' panicked at src/utils/logs.rs:32:10:**

Solution:
```
mkdir -p ~/.config/toutui
cp /usr/share/toutui/config.example.toml ~/.config/toutui/config.toml
```
**Error: No secret found in .env**

Solution:

Token encryption in the database (NOTE: replace 'secret'):
```
echo 'TOUTUI_SECRET_KEY=secret' >> ~/.config/toutui/.env
```

## Missing dependencies 
During installation, the script may fail due to a missing dependency (this may especially happen during rust compilation time).
1) Enter your password if it's asked.
1) Read the error message to check which dependency is missing.
    - For example, you may need to install `openssl`.
2) Once the missing dependency is installed, run the installation script again: 
    - `./hello_toutui.sh install`
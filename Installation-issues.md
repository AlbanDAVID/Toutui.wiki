## Missing dependencies with automatic installation (hello_toutui)
During installation, the script may fail due to a missing dependency (this may especially happen during rust compilation time).
1) Enter your password if it's asked.
1) Read the error message to check which dependency is missing.
    - For example, you may need to install `openssl`.
2) Once the missing dependency is installed, run the installation script again: 
    - `./hello_toutui.sh install`
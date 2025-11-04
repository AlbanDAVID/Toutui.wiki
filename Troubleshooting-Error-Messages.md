## shasum: hello_toutui.sh: No such file or directory
If you try to do `toutui --update` or `toutui --uninstall`

You will have this error message : `shasum: hello_toutui.sh: No such file or directory`


Solution : 

For an update: 
```
bash -c 'expected_sha256="b5c41bcd3c480fd2ca6ec0031ccecf2cf7cf4ae01f591cad64a320fa7d72331d" export expected_sha256 tmpfile=$(mktemp) && curl -LsSf https://github.com/AlbanDAVID/Toutui/raw/stable/hello_toutui.sh -o "$tmpfile" && bash "$tmpfile" update && rm -f "$tmpfile"'
```

For uninstall: 
```
bash -c 'expected_sha256="b5c41bcd3c480fd2ca6ec0031ccecf2cf7cf4ae01f591cad64a320fa7d72331d" export expected_sha256 tmpfile=$(mktemp) && curl -LsSf https://github.com/AlbanDAVID/Toutui/raw/stable/hello_toutui.sh -o "$tmpfile" && bash "$tmpfile" uninstall && rm -f "$tmpfile"'
```


## Login

### builder error: relative URL without a base                                             
> add http:// or https:// before your server address.   
Valid server address formats : e.g. http://localhost:13378 , http://192.168.2.1:13378, https://myserver.com

### error sending request for url (https://yourserver/login or https://yourserver//login): error trying to connect: dns error: failed to lookup address information: No address associated with hostname
> Generally, it appears if the server can't be reached (so it's more of an issue on the server side or internet connection issue). Retry later.

### Login failed
> wrong username and/or password 

## Launch Toutui from an app launcher 

Not supported on macOS.

Works only if you have installed toutui on linux with the first option (`Use binary`).

You can change the path in `Exec` variable from `~/.local/share/application/toutui.desktop` file.

If it does not work, maybe you have to configure something in your app launcher.

You can also try this : 

`ln -s $(which <your_favorite_terminal>) /usr/bin/xdg-terminal-exec`
(may require sudo)










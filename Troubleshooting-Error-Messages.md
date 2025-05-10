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











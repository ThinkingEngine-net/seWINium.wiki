# General Design

[Basic Web Server] -> [Function Manager] -> [Custom functions]

# How it works
1. The web server receives the request.
2. Translates request (URL) into a function (prepend fs_ and replace / with _ ).  For example "/my/new/function" would translate to "fs_my_new_function".  All simplified to lowercase.
3. Call function with parameters (URL parameters).
4.  Function takes action and returns resp[onse (JSON).



**_Just add a new function to the code accepting the parameters_**

# Security
This driver could be open to abuse and as such steps have been taken to limit this effect.
* Only accepts the request from 127.0.0.1 (local interface).
* Required matching passpharse that is configured for the driver being sent in the request (to be implemented)
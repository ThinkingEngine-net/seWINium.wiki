# General design

[Basic Web Server] -> [Function Manager] -> [Custom functions]

# How it works
1. The web server receives the request.
2. Translates request (URL) into a function (prepend fs_ and replace / with _ ).  For example "/my/new/function" would translate to "fs_my_new_+function".  All simplified to lowercase.
3. Call function with parameters (URL parameters).
4.  Function takes action and returns resp[onse (JSON).



**_Just add a new function to the code accepting the parameters_**


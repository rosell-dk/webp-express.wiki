**.htaccess is not writable**
The plugin needs to write its redirection rules into the Apache configuration file. If it cannot do that, it cannot function.
To fix this, simply change the permission of the '.htaccess' file, granting *write* permission to the server. It is located in the root of your wordpress installation
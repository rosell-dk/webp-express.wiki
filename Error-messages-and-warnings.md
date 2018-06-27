## .htaccess is not writable
The plugin needs to write its redirection rules into the Apache configuration file. If it cannot do that, it cannot function, and therefore it disables itself.

To fix this, simply change the permission of the '.htaccess' file, granting *write* permission to the web server. It is located in the root of your wordpress installation

## WebP Express could not create a subfolder in your upload folder
WebPExpress stores the converted files in a folder "webp-express", in the upload folder. The upload folder is typically located in your 'wp-content'-folder, but can be configured differently. Anyway, as a preparation, WebP Express generates the [upload]/webp-express folder upon activation. If it fails doing that, you will get this error. Your job is now to make the upload folder writable, by setting the file permissions.
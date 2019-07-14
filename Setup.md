## setup on your webserver
1. Drag contents of downloaded .zip archive into your preferred directory.
2. Fill in/edit values of `config.php` file.
3. Set write permissions in the directory **/public/images** for your web server user **recursively**.

If you have problems with setting up your web server, please avoid creating a new issue and look through the closed issues first - there is likely someone who has already had the same issue!

# ShareX setup
Below is an example of how the ShareX custom uploader should be configured to work correctly with imageserve. The fields should be replaced with the corresponding values in your `config.php` file.

![sharex diagram 1](https://iaero.me/i/xAQ5f) ![sharex diagram 2](https://iaero.me/i/GpTLD)

**Regex from response**: `[^,]*$`  
**URL**: `http://your.domain/$regex:1$`
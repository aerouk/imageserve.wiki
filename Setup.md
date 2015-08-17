# setup
Below is an example of how ShareX should be configured to work with imageserve. Obviously, you'll need to change the 'password' POST field to whatever you set it to in your `config.php` file, and also the URL at which imageserve is hosted. In my example, it's set to `http://imageserve/`.

![sharex diagram](http://iaero.me/i/MuPxA)

**Regex from response**: `[^,]*$`  
**URL**: `http://your.domain/$1$`

## setting up on the server
1. Drag contents of downloaded zip file into your preferred directory.
2. Setup config file according to your preferences.
3. Set write permissions in the directory **/public/images** for your web server user (or just 777 if you're really lazy) **recursively**.

If you have problems with this, consult Google.
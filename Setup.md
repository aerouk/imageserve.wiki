# setup
Below is an example of how ShareX should be configured to work with imageserve. Obviously, you'll need to change the 'password' POST field to whatever you set it to in your `config.php` file, and also the URL at which imageserve is hosted. In my example, it's set to `http://imageserve/`.

![sharex diagram](http://iaero.me/i/MuPxA)

**Regex from response**: `[^,]*$`  
**URL**: `http://your.domain/$1$`  
Please note: In ShareX 12.3+ the way regex is handled has been changed. Please use `$regex:1$` instead of `$1$`.  
Many thanks to [NicholasG04](https://github.com/NicholasG04) for [pointing this out](https://github.com/aerouk/imageserve/issues/52).

## setting up on the server
1. Drag contents of downloaded zip file into your preferred directory.
2. Setup config file according to your preferences.
3. Set write permissions in the directory **/public/images** for your web server user **recursively**.

If you have problems with this, consult Google.
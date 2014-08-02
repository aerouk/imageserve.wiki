# setup
Below is an example of how ShareX should be configured to work with imageserve. Obviously, you'll need to change the 'password' POST field to whatever you set it to in your `config.php` file, and also the URL at which imageserve is hosted. In my example, it's set to `http://imageserve/`.

![sharex diagram](http://iaero.me/i/MuPxA)

**Regex from response**: `[^,]*$`  
**URL**: `http://your.domain/$1$`
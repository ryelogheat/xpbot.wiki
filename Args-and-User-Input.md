# Args / user input
**Do not include *commas* or *double quotes* with your args**

* ```-t``` | *Trackers* | Required
   * This is how you specify which site you upload to
   * e.g. ```python3 auto_upload.py -t BHD BLU```

<br></br>

* ```-p``` | *Path* | Required
  * Use this to specify which file or folder you want to upload
   * e.g. ```python3 auto_upload.py -t ABC -p /home/user/Videos/file.mkv```

<br></br>

* ```-batch``` | *batch_mode* | Optional
  * This is related to `-p` in the way that this will systematically upload all the files in a folder that you specify via `-p`
  * The requirements for this to work are:
    * 1\. You need to select a folder with `-p` (Not an individual file)
    * 2\. Need to have more then 1 file/folder in the directory you specified using `-p`
  * e.g. ```python3 auto_upload.py -t ABC -p /home/user/Videos/partial_airing_tv_show/ -batch```

<br></br>

* ```-tmdb``` | [*TMDB*](https://www.themoviedb.org/) | Optional
   * Manually provide the **TMDB** instead of relying on script API
   * It's recommended to use this arg if ```auto_mode=true``` but that's not a requirement
   * e.g. ```python3 auto_upload.py -t ABC -tmdb 278```

<br></br>

* ```-imdb``` | [*IMDB*](https://www.imdb.com/) | Optional
   * You can use the **IMDB ID** to get the **TMDB ID** through the **TMDB API** ```/find/{external_id}``` endpoint
   * Do not forget to include the **tt** that proceeds the numerical part
   * e.g. ```python3 auto_upload.py -t ABC -imdb tt0111161```

<br></br>

* ```-anon``` | *Anonymous* | Optional   
   * No input needed after the arg, just pass in ```-anon``` and the upload will be uploaded anonymously
   * ```python3 auto_upload.py -t ABC -anon```

<br></br>

* ```-title``` | *Title* | Optional
   * This is used to manually set to the torrent title & not auto-generate it
   * You must enclose the title you want in double quotes
   * e.g. ```python3 auto_upload.py -t ABC -title "movie.2010.1080p.encode" -anon```

<br></br>

* ```-type``` | *Content Type* | Optional
   * You can manually specify the content type if the script (guessit) is unable to correctly detect it
   * possible content types are `movie` & `tv`
   * e.g. ```python3 auto_upload.py -t ABC -type movie```

<br></br>

* ```-e``` | *Edition* | Optional
   * This is typically auto extracted from the filename but in the rare case when the encoder doesn't include that info in the filename
   * e.g. ```python3 auto_upload.py -t ABC -e Criterion Collection -anon```

<br></br>

* ```-disc``` | *Bluray Disc* | Optional
   * **Required for Raw Blurays!**
   * If you're uploading a Raw Bluray disc, you need to pass this arg so we know to use bdinfo instead of mediainfo and do a few other "full disc" tasks later
   * e.g. ```python3 auto_upload.py -t ABC -p /home/user/Videos/bluray_folder/ -disc```

<br></br>

* ```-reupload``` | *Re-Upload* | (for use with autodl)
   * This is used with the [automatic re-uploading](https://github.com/ryelogheat/xpbot/wiki/autodl-irssi-automatic-re-uploading) option. Don't pass unless you know what you're doing.

<br></br>

* **Internal** (multiple args) | Optional
  * If you are an internal member on whatever site, you have some extra options when uploading
  * This will only work if your account is already in a *Internal* site class
  * Possible args: `-internal` `-freeleech` `-featured` `-doubleup` `-sticky`
   * e.g. ```python3 auto_upload.py -t ABC -p /home/user/Videos/file.mkv -internal -doubleup```
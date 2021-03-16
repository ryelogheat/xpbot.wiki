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

* ```-e``` | *Edition* | Optional
   * This is typically auto extracted from the filename but in the rare case when the encoder doesn't include that info in the filename
   * e.g. ```python3 auto_upload.py -t ABC -e Criterion Collection -anon```

<br></br> 

* ```-disc``` | *Bluray Disc* | Optional
   * **Required for Raw Blurays!**
   * If you're uploading a Raw Bluray disc, you need to pass this arg so we know to use bdinfo instead of mediainfo and do a few other "full disc" tasks later
   * e.g. ```python3 auto_upload.py -t ABC -p /home/user/Videos/bluray_folder/ -disc```
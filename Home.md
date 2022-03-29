## XpBot Wiki

### [Video usage examples](https://github.com/ryelogheat/xpbot/wiki/Video-examples)

### [Available args & user input](https://github.com/ryelogheat/xpbot/wiki/Args-and-User-Input)

### [config.env breakdown](https://github.com/ryelogheat/xpbot/wiki/config.env)

### [/site_templates/*.json guide](https://github.com/ryelogheat/xpbot/wiki/Tracker-Templates)

### [Automatic re-uploading (autodl)](https://github.com/ryelogheat/xpbot/wiki/autodl-irssi-automatic-re-uploading)

### [Customizing Torrent Description](https://github.com/ryelogheat/xpbot/wiki/Customizing-Torrent-Description)


## Usage Examples

1. Upload to BHD drafts with manually selected TMDB ID
     * See [video example](https://asciinema.org/a/410179)
2. Upload to **Beyond-HD** & **Blutopia** with movie file in **/home/user/Videos/movie.title.year.bluray.1080p.etc.mkv**
    * ```python3 auto_upload.py -t BHD BLU -path /home/user/Videos/movie.title.year.bluray.1080p.etc.mkv```
3. Upload movie **anonymously** to **AsianCinema** with manually specified **TMDB** & **IMDB** IDs
    * ```python3 auto_upload.py -t acm -p /home/user/Videos/movie.title.year.bluray.1080p.etc.mkv -imdb tt0111161 -tmdb 278 -anon```

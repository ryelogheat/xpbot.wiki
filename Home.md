# XpBot Wiki

### [Available args & user input](https://github.com/ryelogheat/xpbot/wiki/Args-and-User-Input)

### [config.env breakdown](https://github.com/ryelogheat/xpbot/wiki/config.env)

### [/site_templates/*.json guide](https://github.com/ryelogheat/xpbot/wiki/Tracker-Templates)

## Supported Sites:
  * `BHD` `BLU` `ACM` `R4E`


## Usage Examples

1. Upload to BHD drafts with manually selected TMDB ID
     * See [Video example](https://belko.pw/upload_draft_bhd.webm)
2. Upload to **Beyond-HD** & **Blutopia** with movie file in **/home/user/Videos/movie.title.year.bluray.1080p.etc.mkv**
    * ```python3 auto_upload.py -t BHD BLU -path /home/user/Videos/movie.title.year.bluray.1080p.etc.mkv```
3. Upload movie **anonymously** to **AsianCinema** with manually specified **TMDB** & **IMDB** IDs
    * ```python3 auto_upload.py -t acm -p /home/user/Videos/movie.title.year.bluray.1080p.etc.mkv -imdb tt0111161 -tmdb 278 -anon```

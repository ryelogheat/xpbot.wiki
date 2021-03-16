### How exactly `/site_templates/*.json` works
1. Each site is going to have some small differences in the required API key/values as well as what info we can pass in
    * A simple example of this would be the *resolution / source*  sites have you select
    * BHD has `BD Remux` clumped in with other resolutions (??) while still leaving `Bluray` as a `source` option

2. So `site_templates/` purpose is to set our own standard and translate other sites to our style
    * The most obvious example of this is the `translation` dict which matches our info 'name/key' to each site, this can be seen below
    *
        ```
        "translation": {
            "dot_torrent": "file",
            "torrent_title" : "name",
            "description": "description",
            "mediainfo": "mediainfo",
            "type": "category_id",
            "source": "source",
            "resolution": "type",
            "tmdb": "tmdb_id",
            "imdb": "imdb_id",
            "anon": "anon",
            "live": "live",
            "sd": "sd",
            "tvdb": "tvdb",
            "mal": "mal",
            "igdb": "igdb",
            "optimized": "stream",
            "nfo_file": "nfo_file"
        },
        ```
    * In the example above ^^ we convert our `torrent_info` dict to fit into BHDs API parameters
        * e.g. in the script we assign `dot_torrent` to the path of the generated .torrent file 
            * BHD want it passed as `file`
            * BLU & ACM want it passed as `torrent`

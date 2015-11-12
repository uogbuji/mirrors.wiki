# The mirrors


 * http://mirror.ogbuji.net/www.the-flea.com/
 * http://mirror.ogbuji.net/shitcreek.a...com/index.html
 * http://mirror.ogbuji.net/www.the-chimaera.com/
 * http://mirror.ogbuji.net/paulashouseoftoast.blogspot.com/

# General notes on mirroring

## wget

```
wget -mkpP . http://paulashouseoftoast.blogspot.com/
```

 * Also useful:
  * --adjust-extension
  * --restrict-file-names=ascii
  * Here's a [note on preserving inbound links after mirroring which includes query components](http://serverfault.com/questions/349673/how-to-serve-a-wget-mirrored-directory-of-files-with-questionmarks-in-them)

## HTrack

```
httrack http://2011.example.com -w -O . -%v --robots=0 -c1 -%e0
```

Notes:

* -K option would produce absolute links
* -c1 option makes just one request at a time. Use e.g. -c10 if it's OK to blitz the original

## Some others

* [SiteSucker](http://ricks-apps.com/osx/sitesucker/index.html) (on Mac)

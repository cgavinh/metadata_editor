# metadata_editor

# Resources
## ExifTools
[Tag Index](https://exiftool.org/TagNames/)
List all IPTC extension tags : ``` exiftool -XMP-iptcExt:All DSCF0001_A.jpg```
Add the "-s3" option to list values only: ``` exiftool -XMP-iptcExt:All DSCF0001_A.jpg -s3```


## Tag Utility
Add a tag with ```tag --add "[New Tag to be added]" [file]```

list current tags with ``` tag -l [file] --no-name```

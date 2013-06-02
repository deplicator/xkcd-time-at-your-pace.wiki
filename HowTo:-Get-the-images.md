###With Python:

1. Download the [data.txt](http://geekwagon.net/projects/xkcd1190/data/data.txt).
1. Install Python 3
1. Execute this script:

```python
from urllib.request import urlretrieve
from os.path import exists
with open("data.txt") as data:
    i = 1
    for line in data:
        url = line.strip()
        if url != "":
            path = "./images/{0}.png".format(i)
            if exists(path):
                print("Skipping Frame {0}".format(i))
            else:
                print(urlretrieve(url, path))
            i += 1
```
it will store the images in a `images` folder, so create this one before starting it.

###Bourne Shell (Linux)
[Gist](https://gist.github.com/lucaswerkmeister/5694516), [raw](https://gist.github.com/lucaswerkmeister/5694516/raw/2c00ba5715368fcc126396750d9e2d7316a642f5/getImages.sh)
```sh
#!/bin/sh
mkdir data/frames 2> /dev/null # create the images folder, but don't show an error message if it already exists
set i=1; # counter
set filename=; # file name, not used yet
i=1; # actually initialize counter
curl --silent geekwagon.net/projects/xkcd1190/data/data.txt | \
	while read line; do # for each line in data.txt, do the following:
		line=`echo $line | tr -d ' '`; # remove all spaces
		if [ ! "$line" = "" ]; then # check that line is not empty
			filename="data/frames/$i.png";
			if [ ! -f $filename ]; then # check that image does not exist
				curl --silent $line -o $filename; # write image
			fi
			i=`expr $i + 1` # increment counter
		fi
	done;
```
Known issues: [frame 1](http://geekwagon.net/projects/xkcd1190/images/1.png) from geekwagon.net 404's. An error in data.txt :(
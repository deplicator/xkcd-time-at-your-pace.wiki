**With Python:**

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
## Requirements
You only need [NodeJS](http://nodejs.org/) in order to use the compiler, if you don't know how to install it you can go to [their donwload page](http://nodejs.org/download/) and read the docs for your platform there, they have a nice documentation on that subject :)

If you use Windows it's just a setup file, if Linux, building from source is super easy so I recommend that method.

## Using npm
Once node is installed you can use [npm](https://npmjs.org/) to install Blueberry by doing

```npm install -g Blueberry```

## Without npm
If you don't want to use npm simply download the [latest version](https://github.com/gosukiwi/Blueberry/archive/master.zip) or clone it ```git clone git://github.com/gosukiwi/Blueberry.git```. Once you've got the source code, you can compile by doing ```bin/tea compile myFolder```.

Of course, using ```tea``` this way is not very practical, so on Linux, you can symlink the __tea__ file to your ```/bin``` directory so you can call it from anywhere with just __tea__, on Windows, add the path to the ```bin``` folder of the source code you downloaded to your __ENV PATH__ so you can run __tea__ from the command line.
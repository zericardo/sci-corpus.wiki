First, you need to download the code or the executable for your operating system.

* [Repository code](https://github.com/zericardo182/sci-corpus.git)
* [Distributions](https://sourceforge.net/projects/scicorpus/)

## Running from executable
Sorry, no distribution available yet. We will provide executable as soon as possible on Source Forge website.

## Running from code

To run the code you need to execute the following line:

`$ python scicorpus.py `

* Tips: if you are on Windows, associate the .py file file Python interpreter and execute with a double click. If you prefer, create a shortcut in desktop area.

If is shown some dependencies fault, please read the text bellow.

## Installing from code

Before you install Sci Corpus, you must install some dependencies as follows:

1. [Python](https://www.python.org/downloads/) 2.7.5 or later, not Python 3.
2. [PySide](http://qt-project.org/wiki/Get-PySide) 1.2.1 or later.

The dependencies bellow are not always required because some distribution of Python already have it.

3. SQLite x.x or later.

After that, open a terminal and execute, inside sci-corpus package you download:

`# python setup.py install`

It will check the dependencies and run the installer which will install your sci-corpus in python/dist-packages. If any dependence was not checked, please, provide the installation for it.

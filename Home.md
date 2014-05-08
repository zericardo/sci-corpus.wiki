# Welcome to Sci Corpus

![Sci Corpus Logo](https://github.com/zericardo182/sci-corpus/raw/master/sci_corpus/ui/icons/Logo_Sci_Corpus_Without_Version.png)

### Your Scientific Corpus Manager

Sci Corpus was created to help you to manage your personal corpus from scientific texts such as articles, reviews, letters, etc. It was based on scientific writting techniques presented by Professor's Chu and Xuxa :). More information can be found here [Escrita Científica](www.escritacientifica.com).

We will write more information about it, as soon as possible!

**Authors:** [Daniel C. Pizetta](https://github.com/dpizetta), [Jose R.F. Ronqui] (https://github.com/zericardo182), [Tiago Campos](https://github.com/tiagocampo) all of them are Computational Physicists at Institute of Physics of Sao Carlos - University of Sao Paulo - Brazil.

## First steps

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

## First running

If you never have opened Sci Corpus, when you first run, it will asked you to provide a workplace name.
This workplace will be the place where you will put your files, not restrictively, but preferable. 
We recommend to you leave the option to create a folder Sci Corpus. If this folder exists you just need to use it.

TIPS: If you would like to synchronize your files between machines and devices, do it following the steps bellow:

1. Create a folder named as Sci Corpus in your sync folder (like DropBox, Copy, SyncTorrent);
2. On Windows or Linux: If you are using executable, put it inside the this folder, before you first open it. If you are using the code; do nothing;
3. Open your Sci Corpus program;
4. When you are asked by a workplace, choose the folder created in step 1, and unchecked the option to create a folder Sci Corpus, because it was previously create by you. Idem for other operational system, if you have more then one;
5. The program will create a new folder, if it not exists, called Examples;
6. Enjoy !

## Opening a file (db)

## Importing a file (xml,csv)

At this time we not provide many functions to ensure import data securely. Keep in mind that when you import the content is always added in the file (.db) opened. So, before import a new file, we recommend to you close you working file and make the import with a blank file to check its consistency. 

### XML file format

### CSV file format

Please, use a ; (semi-colon) as separator and " (double quote) to mark strings. Other formats will not work.
Each column represents a category, sentence and reference and each row represents an entry. The order of the columns are important.

| Section | Sub Section | Function | Sentence | Reference |

## Categories

Categories are the division and classification you would put your sentences to compose you _corpus_. Each category has some common functions like ADD, UPDATE and REMOVE.

### Section

Explain what is.

### Sub Section

### Function

## Sentence

### Reference

## Data operations

* ADD: add a new category in its place. Note that, for Sub Category and Function you can select a previously category to insert. Examples:... Figures: ....
* UPDATE: it update your category, but at this moment just a simple update is provided, each means you can just update the name, not its classification. Examples: ... Figures: ...
* REMOVE: it will remove the selected field.

## Visualization

Such as categories and sentences are disposed on viewers. Each category has individual list view and when you select an element, next list will be update with this selection. If you select two or more elements in the same category list view will provide you a AND function. Examples: ... Figures: ...

To simplify the work and provide another form to visualize your data, you can see the sentences in a table view. You can change the fields that are visualized there adding or removing.

## Configuration files

There is a configuration file called **scicorpus.ini** (hidden file) that contains your preferences and it will stay in your home folder. If you have more then one OS or machine, you need to configure each one just one time, each. In the future we will provide an import/export preferences.
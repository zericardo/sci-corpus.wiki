## First steps

If you never have opened Sci Corpus, when you first run, it will asked you to provide a workplace name.
This workplace will be the place where you will put your files, not restrictively, but preferable. 
We recommend to you leave the option to create a folder Sci Corpus. If this folder exists you just need to use it.

TIPS: If you would like to synchronize your files between machines and devices, do it following the steps bellow:

1. Create a folder named as Sci Corpus in your sync folder (like DropBox, Copy, SyncTorrent);
2. a. If you are using executable, on Windows or Linux, put it inside the folder, before you first open it;
2. b. If you are using the code; do nothing;
3. Open your Sci Corpus program;
4. a. When you are asked by a workplace, choose the folder created in step 1, and unchecked the option to create a folder Sci Corpus, because it was previously create by you;
4. b. Idem for other operational system, if you have more then one;
5. The program will create a new folder, if it not exists, called Examples and some configuration files with extension .ini - do not delete it;

## Opening a file (db)

## Importing a file (xml,csv)

At this time we not provide many functions to ensure import data securely. Keep in mind that when you import, the content is always added in the file (.db) opened. So, before import a new file, we recommend to you close you working file and make an import with a blank file to check its consistency. 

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

There are two configuration files a scicorpus.ini that has initial configuration and a scicorpuspref.ini where we save your personal preferences.
    * scicorpus.ini file must be together executable, always;
    * scicorpuspref.ini file must be into the folder that is your workplace, always;
    * Do not delete or change those files manually;

## First steps

If you never have opened Sci Corpus, when you first run, it will asked you to provide a workplace name.
This workplace will be the place where you will put your files, not restrictively, but preferable. 
We recommend to you leave the option to create a folder Sci Corpus. If this folder exists you just need to use it.

When you download the code you can find a folder named examples, with of course, examples of .db file and even .xml and .csv.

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
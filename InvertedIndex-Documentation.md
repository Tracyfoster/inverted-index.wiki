# An implementation of the inverted index data structure.

**Kind**: global class
**Author**: Tracy Ezebuike

* InvertedIndex
    * new InvertedIndex()
    * instance
        *  .createIndex(fileName, books) ⇒ void
        *  .getIndex(filename) ⇒ Object
        *  .searchIndex(phrase, filename) ⇒ Object
    * static
        * .readFile(file) ⇒ Promise
        * .validateFile(fileToValidate) ⇒ Object
        * .tokenize(words) ⇒ Array

## new InvertedIndex()

Creates an instance of InvertedIndex.


## invertedIndex.createIndex(fileName, books) ⇒ void

Creates an index for an array of books.

**Kind:** instance method of InvertedIndex

Param	|Type	|Description
----- | ----- | -----
filename | String	| The name of the file the books come from
books	| Array	| The books to be indexed

## invertedIndex.getIndex(filename) ⇒ Object

Gets the index for a particular file.

**Kind**: instance method of InvertedIndex
Returns: Object - - Index for a file

Param |	Type |	Description
---- | ----| ----
filename | String | Name of the file to be retrieved


## invertedIndex.searchIndex(phrase, filename) ⇒ Object

Searches the inverted index for (a) given keyword(s).

**Kind:** instance method of InvertedIndex
Returns: Object - resultIndex - Object literal containing matching books

Param | Type | Description
---- | ---- | ----
phrase | String | String of keyword(s) to search for
filename | Array | Name of file to be searched or All

## InvertedIndex.readFile(file) ⇒ void

Reads the data from an uploaded file.

**Kind:** static method of InvertedIndex

Param | Type | Description
---- | ---- | ----
file | File | The file to be read

## InvertedIndex.validateFile(fileToValidate) ⇒ Object

Checks passed data for conformity to proper structure: an array of object literals each having a "title" and a "text" property.

**Kind:** static method of InvertedIndex

Param | Type | Description
---- | ---- | ----
fileToValidate | Array | Data to be validated

## InvertedIndex.tokenize(words) ⇒ Array

Parses a passed string into individual words.

**Kind:** static method of InvertedIndex

Param | Type | Description
---- | ---- | ----
words | String | String to be tokenized
# Config File Syntax
Config Files are read by a custom parser. The config language was designed to be as flexible as possible, requiring few special characters. To accommodate this, each statement must be alone on a single line.

### White Space - white space is ignored outside of paths, this includes at the end of paths
The following lines are equivalent:

    File=~/some/path
    File = ~/some/path
    File    =   ~/some/path
    File  =             ~/some/path
    File = ~/some/path  /* comment */

The following lines are **NOT** equivalent:

    File = ~/some/pathWithoutASpace
    File = ~/some/path With A Space

### Keywords - keywords are case insensitive
The following lines are equivalent:

    FILE = ~/some/path
    File = ~/some/path
    file = ~/some/path

### Lists - lists expand to multiple expressions for each element in the list
The following line-blocks are equivalent:
    File = ~/some/directory/first/file
    File = ~/some/directory/second/file

    File = [ ~/some/directory/first/file, ~/some/directory/second/file ]

    File = ~/some/directory/[ first/file, second/file ]

    File = ~/some/directory/[ first, second ]/file
    File = ~/some/directory/[ first, second, ]/file

*A comma may optionally be included at the end
### Math - mathematical expressions can be added in place of numbers
The following lines are equivalent:

    MaxHistory = 6
    MaxHistory = 2 * 3
    MaxHistory = { 2 * 3 }

*Int and Float type options automatically enter a math block 

The following are valid operators:

    Addition:       num1 + num2
    Subtraction:    num1 - num2
    Multiplication: num1 * num2
    Division:       num1 / num2
    Exponentiation: num1 ^ num2
    Modulo:         num1 % num2

### Numbers - numbers can be writen in either integer or decimal form, and will be evaluated to the correct type for the option
The following lines are equivalent for Integer Options:

    MaxHistory = 5
    MaxHistory = 5.0
    MaxHistory = 5.4
    MaxHistory = 4.5

The following lines are **NOT** equivalent for Float Options:

    TopDecayRate = 5
    TopDecayRate = 5.4

### Comments - comments are anything srurrounded by '/* */' & can be included anywhere in a line
The following lines are equivalent & valid:

    File = ~/some/path /* this is a comment about the included file */
    File = /* this is a comment about the included file */ ~/some/path
    File = ~/some//* this is a comment about the included file */path

### Escape Character - the escape character '\\' can be placed before a block to indicate it is normal text
The following line reads /\*path/with\*/ as a comment:

    File = ~/some/*path/with*/a/comment 
        -> Path: ~/some/a/comment

The following line read \\/\*path/with\*/ as the path segment /\*path/with\*/:

    File = ~/some\/*path/with*/a/comment
        -> Path: ~/some/*path/with*/a/comment

The following line reads [brackets] as a single element list:

    File = ~/some/path/with/list[brackets]
        -> Path: ~/some/path/with/listbrackets

The following line read \\[brackets] as the path segment [brackets]:

    File = ~/some/path/with/list\[brackets]
        -> Path: ~/some/path/with/list[brackets]

The following line read [sub, list, brackets] as a sub list:

    File = ~/some/[path, with, [sub, list, brackets]]
        -> Path: ~/some/path
        -> Path: ~/some/with
        -> Path: ~/some/sub
        -> Path: ~/some/list
        -> Path: ~/some/brackets

The following line read \\[sub\\, list\\, brackets\\] as the path segment [sub, list, brackets]:

*unfortunately, for sub-lists, the opening brackets/commas/closing brackets must be escaped separately

    File = ~/some/[path, with, \[sub\, list\, brackets\]]
        -> Path: ~/some/path
        -> Path: ~/some/with
        -> Path: ~/some/[sub, list, brackets]



The following line read {5} as a arithmentic expression:

    File = ~/some/path/with{5}
        -> Path: ~/some/path/with5

The following line read \\{5} as the path segment {5}:

    File = ~/some/path/with\{5}
        -> Path: ~/some/path/with{5}

### Example Config

    /* Longhorn Configuration File */
    /* Library Paths */
    LibraryPath = ~/Music
    /*
    /* Unused Library Paths */
    LibraryPath = ~/unused/path/1
    LibraryPath = ~/unused/path/2
    LibraryPath = ~/unused/path/3
    */
    /* Settings */
    MaxHistory = 100
    TopSongsLen = 500
    TopAlbumsLen = 100
    TopArtistsLen = 20
    TopDecayRate = 7 / 10
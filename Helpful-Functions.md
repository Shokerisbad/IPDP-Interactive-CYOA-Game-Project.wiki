I've created this pages to add useful functions that were made for problems found during development.

## InsertNewLine
`function insertNewlines(str) {
    return str.replace(/(.{1,254})(\s|$)/g, "$1<br />");
}`
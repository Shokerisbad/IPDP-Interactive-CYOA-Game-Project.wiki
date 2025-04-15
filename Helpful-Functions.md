I've created this pages to add useful functions that were made for problems found during development.

## InsertNewLine
``function insertNewlines(str) {`
    
`return str.replace(/(.{1,254})(\s|$)/g, "\\<br />");`
`}``

It adds every 254 characters the "\<br />" tag to add new lines, so we can show way more story without it being one giant row.
## Example
`if(data.text.length > 254) {
                insertNewlines(data.text);
                console.log(data.text);
            }`
# SHDB Manual

db [ add | del | rep | get ] [ parameters... ]


1. Add
`db add <row_key> <value> <db_file>` write a new row_key+value pair to db_file

2. Delete
`db del <row_key> <db_file>` delete row identified by row_key in db_file

3. Replace
`db rep <row_key> "<new_value>" <db_file>` overwrites a value associated with row_key with new_value in db_file

4. Get
`db get <row_key> <db_file>` retrieve data from row identified by row_key in db_file

When any parameter is a string containing white spaces and or escape characters it must be incapsulated in double quotation marks: "string". `db`will return an error message if a parameter is omited.

**row_key** is a unique per **db_file** key used to identify a **value** paired with it. **row_key** can consist of any characters except TAB CR LF NUL characters. 

**value** is the data to be stored in **db_file**, its size is limited only by the operating systems ARG_MAX. Tip: this value could be a tokenized string of values like json. 

**db_file** is the path and filename of a database file which `db` is to operate on. `db` will return an error if **db_file** does not exist or lacks read/write permission. `db` will interpret wildcards (~ *) provided **db_file** is not qouted. Also filenames with path omited will be asumed in pwd.

**new_value** is data to replace **row_key**'s stored value. `db` preserves the database's row order when executing replace commands.

`db` exits with 1 on error and 0 on success.
## Resume

Lists all modules in the terminal and can also apply filters to find items.

## Usage
     
     $> linuxp list --help

     ========================================
      [Usage: list [OPTIONS]](usage: linuxp list [-h] -m {package,alias,script} [-t TAG] [-i ITEM])

      optional arguments:
        --help        [Prefix -h]      Show this message and exit.

      Usage: linuxp list [OPTIONS]:
        --module TEXT [Prefix -m]      Option with module name. [Fixed argument: *package, *alias, *script]
        --tag TEXT    [Prefix -t]      The 'tag' is intended to group the items within each module.
        --item TEXT   [Prefix -i]      The 'item' is the name of the item inside a 'tag'..
     ========================================
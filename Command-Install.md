## Resume

This parameter is used to install the modules, package, alias and script.

## Usage
     
     $> linuxp install --help

     ========================================
      Usage: linuxp install [-h] -m {package,alias,script} [-t TAG] [-i ITEM]

      Optional arguments:
        --help        [Prefix -h]      Show this message and exit.

      Parameters:
        --module TEXT [Prefix -m]      Option with module name. [Fixed argument: *package, *alias, *script]
        --tag TEXT    [Prefix -t]      The 'tag' is intended to group the items within each module.
        --item TEXT   [Prefix -i]      The 'item' is the name of the item inside a 'tag'.
     ========================================
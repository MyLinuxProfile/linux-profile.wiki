## Usage

     $> linuxp add --help
     Usage: add [OPTIONS]

     Options:
       --module TEXT            Option with module name. [ Required Option]             
       --help                   Show this message and exit.

## Exemple
     $> linuxp add --module package

- **PACKAGE TAG [DEFAULT]**:
    - *Example*: 
        - ``You choose``

- **PACKAGE MANAGER:** * [ Option Required ]
    - *Example*: 
        - ``apt-get`` * [ Fixed argument ]
        - ``apt`` * [ Fixed argument ]
        - ``snap`` * [ Fixed argument ]
        - ``deb`` * [ Fixed argument ]
        - ``shell`` * [ Fixed argument ]
        - ``dnf`` * [ Fixed argument ]
        - ``pacman`` * [ Fixed argument ]
        - ``zypper`` * [ Fixed argument ]
        - ``spack`` * [ Fixed argument ]
        - ``brew`` * [ Fixed argument ]
        - ``pip`` * [ Fixed argument ]

- **PACKAGE NAME:** * [ Option Required ]
    - *Example*: 
        - ``You choose``
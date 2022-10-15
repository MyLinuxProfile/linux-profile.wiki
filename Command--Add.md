## Resume

Parameter used to add a new item to the list in your profile file.

## Usage

     $> linuxp add --help

     Documented commands (type help <topic>):
     ========================================
      Usage: linuxp add [-h] -m {package,alias,script}

      Optional arguments:
        --help        [Prefix -h]      Show this message and exit.

      Parameters:
        --module TEXT [Prefix -m]      Option with module name. [Fixed argument: *package, *alias, *script]
     ========================================

## Exemple [package]
     $> linuxp add --module package

- **PACKAGE TAG [DEFAULT]**:
    - *Example*: 
        - ``You choose``

- **PACKAGE MANAGER:** * [ Option Required ]
    - *Example*: 
        - ``apt-get`` * [ Fixed argument ]
        - ``apt`` * [ Fixed argument ]
        - ``snap`` * [ Fixed argument ]
        - ``yum`` * [ Fixed argument ]
        - ``dnf`` * [ Fixed argument ]
        - ``pacman`` * [ Fixed argument ]
        - ``zypper`` * [ Fixed argument ]
        - ``spack`` * [ Fixed argument ]
        - ``brew`` * [ Fixed argument ]
        - ``pip`` * [ Fixed argument ]
        - ``shell`` * [ Fixed argument ]
        - ``deb`` * [ Fixed argument ]

- **PACKAGE NAME:** * [ Option Required ]
    - *Example*: 
        - ``You choose``

## Exemple [alias]
     $> linuxp add --module alias

- **ALIAS TAG [DEFAULT]:**:
    - *Example*: 
        - ``You choose``

- **ALIAS COMMAND:** * [ Option Required ]
    - *Example*: 
        - ``You choose``

- **ALIAS BODY:** * [ Option Required ]
    - *Example*: 
        - ``You choose``

## Exemple [script]
     $> linuxp add --module script

- **SCRIPT TAG [DEFAULT]:**:
    - *Example*: 
        - ``You choose``

- **SCRIPT TYPE:** * [ Option Required ]
    - *Example*: 
        - ``shell`` * [ Fixed argument ]
        - ``python`` * [ Fixed argument ]
        - ``python3`` * [ Fixed argument ]
        - ``ruby`` * [ Fixed argument ]

- **SCRIPT NAME:** * [ Option Required ]
    - *Example*: 
        - ``You choose``

- **SCRIPT SHEBANG:**
    - *Example*: 
        - ``#!/bin/bash``
        - ``#!/usr/bin/env python``
        - ``#!/usr/bin/env python3``
        - ``#!/usr/bin/env ruby``

- **SCRIPT BODY:** * [ Option Required ]
    - *Example*: 
        - ``echo 'LinuxProfile!'``
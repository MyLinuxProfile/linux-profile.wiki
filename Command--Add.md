## Resume

Parameter used to add a new item to the list in your profile file.

## Usage

     $> linuxp add --help
     Usage: add [OPTIONS]

     Options:
       --module TEXT            Option with module name. [package, alias, script]*Fixed argument       
       --help                   Show this message and exit.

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
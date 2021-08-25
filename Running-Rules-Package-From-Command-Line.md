Command Line
===

Monkruls also supports running the rules package from the command line.

Both Linux and Windows are supported as the operating system.

## Command Line Format
The following command can be used to run a rules package from the command line

```
[windows] monkruls.bat 
Usage: monkruls <path to input descriptor>

[linux] monkruls.sh 
Usage: monkruls <path to input descriptor>
```

The `input descriptor` is just a JSON file describing the rules package. The format of the various sections of this file is discussed in the appropriate pages of this guide.

An empty rules package descriptor is documented below

```
{
    "rule_bundles": [],
    "functions": [],
    "data": [],
    "rule_parameters": [],
    "outputs": [],
    "objects": [],
    "simulations": []
}
```

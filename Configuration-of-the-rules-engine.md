Configuration
===

This section discusses the main configuration files inside the rules engine package and how to modify them.

All these files are present at this path - `[monkruls]/conf`. Here `[monkruls]` is the installation path for the server.

## admin.json 
This file contains the password for the server's administrator. It is AES256 encrypted. The file's format is

```
{
    "first_administrators_id":"AES256_encrypted_password",
    "second_administrators_id":"AES256_encrypted_password"
}
```

As many administrators can be set up as required. To encrypt the password, use the `crypt` module inside the Monkshu server at this path `[monkshu]/backend/server/lib/crypt.js`. Here `[monkshu]` is the installation path for the [monkshu](https://github.com/TekMonksGitHub/monkshu) server. Run the command as 

```
node [monkshu]/backend/server/lib/crypt.js encrypt <password you'd like>
```

Then paste this encrypted password inside the `admin.json` file as the value for the administrator's ID. 

## apiregistry.json

This is the API registry that exposes the rule server's APIs. The only editable entry inside this file is the API key, which is the value of the `keys` param. One can change this to any API key required. Multiple keys can be separated with a comma. 

For example to change the API key of the `runrules` API, which exposes the rules engine as an API endpoint, modify the following entry in this file 

```
"/apps/{{app}}/runrules" : "/apis/apiWrapper.js?keys=fheiwu98237hjief8923ydewjidw834284hwqdnejwr79389"
```

Here `fheiwu98237hjief8923ydewjidw834284hwqdnejwr79389` is the current API key, it can be modified to anything else. Selecting long keys is suggested.

It is also suggested to secure the rules engine APIs with a proper API gateway. [APIBoss](https://github.com/TekMonksGitHub/apiboss) is an example of such an API security gateway.

## functions.json
This file contains additional custom function modules. The format for creating such modules is discussed in detail in the [Custom Functions](https://github.com/TekMonksGitHub/monkruls/wiki/Custom-Functions) section.

The contents of the file should either be a path to the custom function module, or, the code for the module itself, inlined using the `filetostring` tool explained in the [Define a custom function manually](https://github.com/TekMonksGitHub/monkruls/wiki/Custom-Functions#defining-a-custom-function-manually) subsection of the custom functions guide. 

## log.json
This file contains the configuration for the logging subsystem. The only editable value in this file is the debug flag which should be turned off, i.e. set to `false`, for production systems to reduce the amount of logging generated and improve the performance of the rules engine.

## monkruls.json
This is the configuration file for the rules engine. The only value that is editable in this file, is the `maxloops` value. This value controls the number of stabilization loops the rules engine should run, before deducing that the rules are causing an infinite cycle or that the facts are not stable. The rules engine can enter an infinite loop if the rules network modifies the object values that it depends upon, infinitely. The value for this parameter ensures the rules engine can break such cycles. Typically `100` is a good value for this parameter. 
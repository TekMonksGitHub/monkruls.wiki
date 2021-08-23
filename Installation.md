Basic Installation
===

**Step 1** Download node.js runtime from https://nodejs.org/en/download/. The latest LTS version is required.

**Step 2** Download the latest release from https://github.com/TekMonksGitHub/monkruls/releases

**Step 3** Install the required node modules using the command, after expanding the release's ZIP file

```
Windows: install.sh.bat
*nix: bash ./install.sh.bat
```
 
## Setup Monkruls as an API Server
**The following steps are optional and only required to run Monkruls under Monkshu as an API based rules server **

**Step 5** For an API-based interface to the rules engine, download the Monkshu framework from https://github.com/TekMonksGitHub/monkshu/releases. Please use the latest release. Unzip Monkshu and Monkruls releases under the same parent folder. For example 

```
rules
  |
   ---- monkshu
  |
   ---- monkruls
```

**Step 6** Change directory to the Monkshu directory and run `mklink.bat/mklink.sh` depending on whether you are on Windows or Linux to link monkruls to run under Monkshu. You must be an admin on windows for this command to work.
```
cd monkshu
[*nix] bash ./mklink.sh monkruls
[windows] .\mklink.bat monkruls
```

**Step 7** Now Monkruls will start as a standard Monkshu application, once step 6 is completed.

***
 
HA Setup
===

**Step 1** Follow the same steps as above, for installing two or more Monkruls API nodes - steps 1 to 7.

**Step 2** A load balancer must be added in front to balance the Monkruls nodes. We have tested NGINX as the HTTP balancer - using the instructions on this URL - https://nginx.org/en/docs/http/load_balancing.html

The diagram below illustrates the HA installation pattern for the Monkruls.

<p align="center">
  <img src="https://raw.githubusercontent.com/TekMonksGitHub/raw/master/monkruls/HAMonkruls.svg">
</p>

***
 
# System Requirements

Minimum recommended system requirements based on medium load - 8 GB RAM, 2 Cores, 5 GB disk space assuming no message persistence, and weekly log rotation.

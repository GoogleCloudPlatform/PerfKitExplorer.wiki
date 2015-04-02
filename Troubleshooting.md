Installation
============

### Compilation fails: `/usr/bin/env: node: No such file or directory`

Ubuntu and Debian install node.js as _/usr/bin/nodejs_, while tools such as _gulp_ typically expect it to be runnable as just _node_. Install the _nodejs-legacy_ package to fix this:

    $ sudo apt-get install nodejs-legacy


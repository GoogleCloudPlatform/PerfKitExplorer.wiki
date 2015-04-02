Installation
============

### Compilation fails: `/usr/bin/env: node: No such file or directory`

Ubuntu and Debian install node.js as _/usr/bin/nodejs_, while tools such as _gulp_ typically expect it to be runnable as just _node_. Install the _nodejs-legacy_ package to fix this:

    $ sudo apt-get install nodejs-legacy

Dashboard editor
================

### Widget shows: `Invalid table name: unset`

Click _Edit Config_ in the ⛭ gear icon at the top right and set _default project_ to the project id. For example, if you're currently viewing _v11-dot-mydashboard.appspot.com_, the project id would be _mydashboard_.
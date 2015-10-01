Enabling JavaScript debugging
=============================

By default, the server deploys minified JavaScript code which makes debugging in Chrome Inspector or similar tools difficult. You can switch to the original source by adding `&debug=1` to the URL.

You can make debug mode active by default by setting the PKE_DEBUG variable in the server environment:

    appcfg.py update -E PKB_DEBUG=1 deploy

At this time, the debug switch only affects Angular code and other external modules, the PerfKitExplorer client code is always compiled with simple optimizations to enable transpiling of ES6 to ES5. Going forward, the intent is to be able to keep all code uncompiled in debug mode.

Installation
============

### Compilation fails: `/usr/bin/env: node: No such file or directory`

Ubuntu and Debian install node.js as _/usr/bin/nodejs_, while tools such as _gulp_ typically expect it to be runnable as just _node_. Install the _nodejs-legacy_ package to fix this:

    $ sudo apt-get install nodejs-legacy

Dashboard editor
================

### Widget shows: `Invalid table name: unset`

Click _Edit Config_ in the ⛭ gear icon at the top right and set _default project_ to the project id. For example, if you're currently viewing _v11-dot-mydashboard.appspot.com_, the project id would be _mydashboard_.
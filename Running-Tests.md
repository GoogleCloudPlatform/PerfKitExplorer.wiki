# Client Tests
The PerfKit Explorer client has unit tests run with karma/jasmine.  Once the installation requirements are completed, tests can be run with the following process (from the project root folder):

  `cd client`
  `karma start`

Environment Setup (client)
The necessary libraries for PerfKit tests are installed using the Node Package Manager (npm).  You can find an installer for NodeJS at http://nodejs.org/download/.  Once Node is installed, use npm to install the remaining packages in a path outside your project root:

  `npm install karma --save-dev`

  `sudo npm install -g karma-cli  // This makes karma globally command-line accessible`

  `npm install karma-jasmine --save-dev`

  `npm install karma-closure --save-dev`

  `npm install karma-chrome-launcher --save-dev`

  `npm install karma-jasmine-html-reporter --save-dev`

  `npm install karma-ng-html2js-preprocessor --save-dev`

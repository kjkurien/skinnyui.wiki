# Preconfiguration

The developer should install nodejs which will have the required tools to run unit tests.

# Testing Framework

We will use Karma/Jasmine and PhantomJS has base testing tools
````

npm install karma karma-jasmine jasmine-core --save-dev
npm install -g karma-cli
npm install requirejs
npm install karma-requirejs --save-dev
npm install phantomjs-prebuilt --save-dev
npm install karma-phantomjs-launcher --save-dev
npm install karma-spec-reporter --save-dev
npm install karma-eslint --save-dev

````

Finally 
````
karma start
````



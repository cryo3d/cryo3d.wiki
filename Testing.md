## Cesium Js API Tests
#### Running the tests
* navigate to the root directory of our project
* change into the Specs directory `cd Specs`
* open SpecRunner.html in the browser
  * passing tests are green, failing tests are red

### Installing Karma & Jasmine
* cd into your cryo3d directory
```
$ npm install karma --save-dev
$ npm install karma-jasmine karma-chrome-launcher --save-dev
$ npm install -g karma-cli
```
* cd into your static directory
```
$ npm install -g jasmine
```
* Run
```
$ karma start
```

## Cryo3d Unit Tests
####Dependencies
* jasmine
* jasmine-core
* karma
* karma-jasmine
* karma-chrome-launcher

#### Running the tests
* navigate to the root directory of our project
* you may need to run `npm install` to make sure all dependencies are installed, do this within the `static/` directory
* make sure you have the chrome browser
* run `karma start`

#### Adding more unit tests
All tests must be written using the Jasmine framework and placed in the static/Tests directory

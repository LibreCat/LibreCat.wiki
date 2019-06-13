An asset pipeline is available to compile the built-in or your own custom css.

### Installation

These steps are only necessary if you want to change the built-in css or use the pipeline to compile your own Sass.

    install node (>= 5.8) and npm
    $ carton exec bin/librecat generate package.json
    $ npm install
    
### Usage

The pipeline will look for a `scss/main.scss` file and generate a `public/css/main.css` file.

To change the built-in css:

    $ npm run build-core-css

To change your custom css:
 
    $ npm run build-css

`build-core-css` will write to the bottom layer (i.e. the core LibreCat app) while `build-css` will use the highest layer that has a `scss/main.scss` file and write to the highest layer that has a `public/css` folder.

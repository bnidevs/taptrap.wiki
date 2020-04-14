taptrap is an made up of static html/js/css resources. however, for file access and web audio api stuff to work correctly, the files must be hosted, as opposed to simply "opened" (i.e using the `file:///` access method).

so, to run taptrap, you need to host these files. this can be done with any static http server. we've primarally been using `http-server` from npm, but any web server works. [here's a list of some server options](https://gist.github.com/willurd/5720255) based on what programs you already have installed (python, php, etc).

use the server to host the files in the `public` folder, then navigate to the site in your browser (will likely be [localhost:8000](http://localhost:8000) or [localhost:8080](http://localhost:8080). see the server output for details.)

once there, you will see the main screen

todo

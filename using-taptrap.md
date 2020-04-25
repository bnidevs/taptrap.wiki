taptrap is an made up of static html/js/css resources. however, for file access and web audio api stuff to work correctly, the files must be hosted, as opposed to simply "opened" (i.e using the `file:///` access method).

so, to run taptrap, you need to host these files. this can be done with any static http server. we've primarally been using `http-server` from npm, but any web server works. [here's a list of some server options](https://gist.github.com/willurd/5720255) based on what programs you already have installed (python, php, etc).

use the server to host the files in the `public` folder, then navigate to the site in your browser (will likely be [localhost:8000](http://localhost:8000) or [localhost:8080](http://localhost:8080). see the server output for details.)

once there, you will see the main screen

taptrap is used by recording sounds, and assigning them to buttons. click the record button to record a sound. you will get a 4-count-in. currently taptrap only supports 120 bpm. when the count becomes 0, the recording starts. the recording stops when you click the record button again, or automatically after the number of beats specified by the input field.

after recording a sound. you can click the "play" button to hear it. if you don't like the result, you can click the recording button to record again and overwrite.

once you're happy with a recording, click the "assign" button, then click any cell to assign the sound to that cell. now, clicking on that cell will play the sound.

You can change a cell's playback mode by clicking the button in the bottom left corner. The three modes are as follows: cut stops a sound before playing it again, overlap will play the sound on top of the existing sound, and loop repeats the sound. If you don't want to click on a cell to activate it each time, you can assigned a hotkey to a cell using the button in the bottom right corner. Click it, then push any key to assign that key to the cell. Then you can push that key instead of clicking that cell.

Additionally, you can use the file input chooser to the left to upload any sound and then assign it. Although do note that the upload does not truncate the sound to a number of beats.

taptrap currently does not save any state on exiting, so do note any sounds and configurations will be lost when closing the page.

TODO add images

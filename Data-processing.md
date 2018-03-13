## Move data from source to Sherlock

If the data is stored on your local computer, use Globus (the third option on [this](http://sherlock.stanford.edu/mediawiki/index.php/DTN) page). If the data is stored on the langcog server, use SCP or rsync (more on this later). Using globus, the videos are automatically put in $SCRATCH, but as this filesystem is not backed up / purged every 6 months, they should be moved to $PI_HOME. Currently, this is where they live, in the xs-face directory. 

## Run Face Detectors

The next step is to run the MTCNN and OpenPose detectors. MTCNN operates on images, not videos, so we need to extract frames first. OpenPose did not work for some reason on directories of images, but instead took in the raw videos, with a flag to rotate the extracted frames (which it did on its own). TODO: Try OpenPose again on extracted frames, as this will make the data processing consistent with MTCNN. 

### MTCNN
TODO: which script to run from where, and where the output is populated, any postprocessing involved, and where resulting data is stored in github for subsequent analysis.

### OpenPose


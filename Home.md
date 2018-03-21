1. Move data to Sherlock
* rsync command
* test: size on server == size on sherlock, maybe frames

2. Extract frame times / timestamps
* show_frames / ffprobe commands
* test: do they agree with one another

3. Extract and Rotate frames
* ffmpeg commands
* test: ffprobe counts == # of images in output
* data folder with output

4. Run MTCNN 
* mtcnn library, bash script to run, specify output, etc
* test: # rows in CSV correspond to # frames

5. Run OpenPose on videos
* singularity / docker scripts? and bash script to use docker
* JSON -> CSV
* test: # rows == # frames
* data folder

6. Merge data?
* combine into giant csv
* other sanity checks
* all data goes here?

7. Preliminary Analyses
* rmd 
* use data in step 6

8. Writeup 
* use data in step 6
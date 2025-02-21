## src (files directly written to drive the buffer and depth data):
	CamParams: folder of yml files used to store camera intrinsics, extrinsics, and sgbm data
	AppLogic: Generates session and buffer data. Renders depth map
	DepthManager: child class of datastreamer. Contains functions to render depth map
	Main: Drives software. Contains main loop
	omnidir: OpenCV file. Helps undistort pictures with omnidirectional distortion params

## Libs (individual libraries invoked by the primary program):
	GLM: Matrix and vector math functions primarily used in Varjo library
	OpenCV: Image displaying and rendering. Stereo vision functionality
	Varjo: Interacts with our headset

## Varjo Common (Extra Varjo imports outside of the main library):
	Datastreamer: Class to contain buffer data from headset
	Globals: Outputs log information and does matrix math. Converts data to Varjo data type
	Session: contains current session of software running. Allows running of concurrent Varjo applications. Stores a callable instance of our data
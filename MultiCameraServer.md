MultiCameraServer is a class that is used to allow switching between multiple camera.

MultiCameraServer server = new MultiCameraServer(2);

This will create a server with two cameras.

To start the server call run() on your camera server object.

To set a camera call setCamera(int cam) on your camera server object and pass in the integer value of the desired camera.

If getCamera() is called on the camera server object the integer value of the current camera is returned.

toggleCamera() iterated to the next camera when called on the camera server object.
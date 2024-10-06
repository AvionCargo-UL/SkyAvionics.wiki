# Package purpose
The purpose of the vision package is to provide functionality for accessing the camera feed, applying filters, detecting ArUco markers, and returning the detected markers.

# VisionThread
The VisionThread class serves as the entry point and main loop for the vision package. Its primary responsibility is to continuously retrieve the camera feed and provide the current frame to the ArucoDetector for marker detection.

## Responsibilities
* **Camera Feed**: Captures live video frames from the camera.
* **Frame Processing**: Passes the captured frames to the ArucoDetector to detect ArUco markers in real-time.
* **Continuous Loop**: Runs in a loop to process frames continuously until the application stops the thread.

:warning: For the moment, thread is not able to return arUco markers to the main thread.
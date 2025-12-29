# Hand Gesture Control System 🖐️🖱️

Hey! Welcome to my **Gesture Recognition** project. This is a really cool system I built using Python that lets you control your computer's mouse and keyboard just by waving your hands in front of the webcam. It uses computer vision (MediaPipe and OpenCV) to track your fingers in real-time.

It's super fun to use for hands-free navigation!

## What it does
- **Left Hand = Mouse**: Move your open palm to move the cursor. Pinch your index finger to click.
- **Right Hand = Keyboard**: Swipe your hand (Left, Right, Up, Down) to simulate arrow key presses.

## How to run it
If you want to try this out on your own machine, here is how you can set it up:

1.  **Install Python**: Make sure you have Python installed.
2.  **Install Libraries**: You need a few libraries to make the magic happen. Run this command:
    ```bash
    pip install opencv-python mediapipe pyautogui
    ```
3.  **Run the App**:
    ```bash
    python main.py
    ```

A window will pop up showing your camera feed. Just show your hands and start controlling!

## Technologies Used
- **OpenCV**: For reading the camera feed.
- **MediaPipe**: For detecting hand landmarks (the skeletal tracking).
- **PyAutoGUI**: For actually moving the mouse and pressing keys.

Feel free to play around with the code and tweak the gestures!


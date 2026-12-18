# DevTool-UE5.9

A C++ plugin for testing physics objects in Unreal Engine 5.9. Grab, rotate, throw, freeze, and reset objects during single-player Play In Editor without changing your character Blueprint.

<img width="480" height="283" alt="DevTool highlighting a physics object in Unreal Engine" src="https://github.com/user-attachments/assets/62680970-9e1a-4396-bcb8-45d2f3b71b4a" />

## Quick start

Copy the `DevMultiTool` folder into your project's `Plugins` directory. Open the project and rebuild the plugin if prompted. Start **Play** and press **F6** to toggle the tool.

| Key | Action |
| --- | --- |
| **E** | Grab or drop an object |
| **Mouse wheel** | Adjust hold distance |
| **R + mouse** | Rotate the held object |
| **X** | Restore its rotation from when you grabbed it |
| **G** | Throw the held object |
| **P** | Pin or unpin the grab point |
| **V** | Freeze a held static mesh in place or unfreeze one under the crosshair |
| **K** / **Backspace** | Save or restore a test checkpoint |

The controls stay visible during play, even when the tool is off.


# Code Samples

![Eye Tracker Gaze](https://user-images.githubusercontent.com/3579516/84325275-3fc66280-ab2f-11ea-8432-f4c7b8aa2557.png)


## Snippets
* main functions
* IsViveProEye()
* get data 120hz
* log data
* heat maps

### Calibration
```csharp
int result = ViveSR.anipal.Eye.SRanipal_Eye_API.LaunchEyeCalibration(System.IntPtr.Zero); // Ptr not implemented so using Zero
```


### Focus

_Note: Focus() wraps the unity API Physic.Raycast()_


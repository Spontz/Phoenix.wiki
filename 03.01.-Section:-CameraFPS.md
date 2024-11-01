# CameraFPS
Sets the camera position (type: FPS). This camera is like an FPS game: The camera target is calculated just with the Euler angles, a section example could be:
```
; CameraMode
; 0=Free Camera: only works in debug mode -> Use "Space" to capture camera file
; 1=Only spline: Reads only spline file, formulas are ignored
; 2=Only formulas: Reads only formulas, spline file is ignored
; 3=Spline+Formulas: Combine spline and formula: For example, you can define a spline, and modify the path via formulas (for example, to sync with the beat)
fCameraMode 0

; Spline file that defines the camera movement
cCameraFile /pool/cameras/camera_fps.cam

; Camera formulas
; Values named "cPosX/cPosY/etc..." are values read from the spline file
sValues PosX:=cPosX;	PosY:=cPosY;	PosZ:=cPosZ;
sValues UpX:=cUpX;	UpY:=cUpY;	UpZ:=cUpZ;
sValues Yaw:=cYaw;	Pitch:=cPitch;	Roll:=cRoll;	Fov:=cFov+15*sin(beat);
sValues Near:=cNear;	Far:=cFar;
```
* `fCameraMode`: allows to change the camera behaviour: using a free mode, using the spline file, using only formulas, or both
* `cCameraFile`: allows to define the spline file that the camera should follow (these files can be created in debug mode, by pressing `space` on the engine)
* Camera formulas allow to modify the camera parameters. You can set values manually, or you can modify the current camera path specified by the spline file by uing the variables "cPosX/cPosY/cPosZ/etc...". Some examples:

Example of absolute values:
```
; Camera formulas
; Values named "cPosX/cPosY/etc..." are values read from the spline file
sValues PosX:=2*sin(t);	PosY:=0;	PosZ:=15;
sValues UpX:=0;		UpY:=1;		UpZ:=0;
sValues Yaw:=-90;	Pitch:=0;	Roll:=0;	Fov:=45;
sValues Near:=0.1;	Far:=1000;
```
Example when only modifying the current path given by a spline (in this example we are modifying the `Fov` based on the `beat`):
```
; Camera formulas
sValues PosX:=cPosX;	PosY:=cPosY;		PosZ:=cPosZ;
sValues UpX:=cUpX;	UpY:=cUpY;		UpZ:=cUpZ;
sValues Yaw:=cYaw;	Pitch:=cPitch;		Roll:=cRoll;	Fov:=cFov+15*sin(beat);
sValues Near:=cNear;	Far:=cFar;
```

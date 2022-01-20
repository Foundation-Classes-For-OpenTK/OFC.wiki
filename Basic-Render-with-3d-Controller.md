[This example](https://github.com/Foundation-Classes-For-OpenTK/OFC/blob/master/Tests/TestSimple.cs) adds the 3dController to the basic render.

The controller keys and mouse bindings are described [[here in the Start function|GLOFC_Controller_Controller3D]]

### Setting up the 3d controller

On load initialises the [[3d controller|GLOFC_Controller_Controller3D]]:

```
gl3dcontroller = new Controller3D();
gl3dcontroller.PaintObjects = ControllerDraw;
gl3dcontroller.MatrixCalc.PerspectiveNearZDistance = 1f;
gl3dcontroller.MatrixCalc.PerspectiveFarZDistance=21000f;
gl3dcontroller.MouseTranslateAmountAtZoom1PerPixel = 0.5f;
gl3dcontroller.ZoomDistance = 50F;
gl3dcontroller.Start(glwfc, new Vector3(0, 0, 0), new Vector3(135f, 0, 0f), 1F);

```

This example sets up the [[3d controller|GLOFC_Controller_Controller3D]] with near and far perspective distances, speed of mouse movement, zoom 1 distance (see controller help). It then starts the controller, hooking it to glwfc, and setting the lookat point (0,0,0) and the eye position by camera position (135,0,0) and zoom (1) using [[PositionCamera|GLOFC_Controller_PositionCamera]].

The default OFC system uses +Z away from the viewer (as per DirectX) but if you want +Z to be near to the viewer, [as per openGL, see Right Handed System](https://learnopengl.com/Getting-started/Coordinate-Systems) then the following bit of code puts it into that mode.

```
bool useopenglcoords = true;        // true for +Z towards viewer. OFC is using mostly +Z away from viewer
if (useopenglcoords)
{
    gl3dcontroller.MatrixCalc.ModelAxisPositiveZAwayFromViewer = false;
    gl3dcontroller.SetPositionCamera(new Vector3(0, 0, 0), new Vector3(0, 0, 100), 0f);
    gl3dcontroller.RecalcMatrices();
}
```

We can also control (and there are other controls,see the class) for the keyboard speed:

```
gl3dcontroller.KeyboardTravelSpeed = (ms,eyedist) =>
{
    return (float)ms / 100.0f;
};
```

The renders are set up as per the [[Basic Render|Basic-Render]]. Note that you hook the paint to the gl3dcontroller, not the glwfc class.  The ControllerDraw in this test also shows you on the title bar the lookat, eye position, camera direction, zoom, distance and field of view.

### System Tick

You also need a system tick, to poll the mouse/keyboard movements.  This is set up by in the constructor:

```
systemtimer.Interval = 25;
systemtimer.Tick += new EventHandler(SystemTick);
systemtimer.Start();
```

And the system tick is

```
private void SystemTick(object sender, EventArgs e )
{
     if ( gl3dcontroller.HandleKeyboardSlewsAndInvalidateIfMoved(true, OtherKeys) )
         gl3dcontroller.Redraw();
}
```

At the bottom is a set of other keys which enhance the standard key usage of Controller3D.  F4 in here switches between perspective mode and top down othographic mode, which is an option in MatrixCalc.

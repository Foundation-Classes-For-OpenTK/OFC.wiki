This class is the main draw system of the OFC.

It associates a [[shader|GLShader]] with a list of [[renderable items|GLRenderableItem]]. 

When its Render function is called, given a [[GLRenderState|GLRenderState]] and a [[GLMatrixCalc|GLMatrixCalc]], it will iterate through the shaders, starting them, drawing all renderable items associated with the shader, and then stopping the shader.

A frame is drawn by using this class, previously set up during the load, and calling the render function.
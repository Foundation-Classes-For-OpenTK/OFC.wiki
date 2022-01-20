The most simplest render is detailed in [Test Render](https://github.com/Foundation-Classes-For-OpenTK/OFC/blob/master/Tests/TestRender.cs) test file. 

This is a windows form, consisting of a docked panel called glControlContainer.  This panel will hold the GLControl from OpenTK

### Making the GL Control

The constructor makes a new GLWinFormControl:

``
            glwfc = new GLOFC.WinForm.GLWinFormControl(glControlContainer);
``

The OnLoad sets up and constructs the render.

### MatrixCalc

First it creates a [[MatrixCalc|GLOFC_GLMatrixCalc]] and initialises it.

``
``

            matrixcalc = new GLMatrixCalc();                            // must make after GL window is made
            matrixcalc.ResizeViewPort(this, glwfc.Size);                // inform matrix calc of window size
            matrixcalc.CalculateModelMatrix(new Vector3(0, 0, 0), new Vector2(135, 0), 50, 0);  // set up the lookat position, the camera direction, the distance and rotation
            matrixcalc.CalculateProjectionMatrix();                     // and set the project matrix

``

This sets up the viewport, and calculates the [model and project matrices](https://learnopengl.com/Getting-started/Coordinate-Systems).

### Next the paint drawback is hooked, which gets called when the GLWinFormControl is ready to paint

``
            glwfc.Paint += Draw;    // register for draw
``

### We now GL shaders to use for the render:

``
            items.Add(new GLColorShaderWorld(), "COSW");
            items.Add(new GLColorShaderObjectTranslation(), "COSOT");
            items.Add( new GLTexturedShaderObjectTranslation(),"TEXOT");
``

The shaders are taken from the stock set which ships with OFC, see [[GLOFC.GL4.Shaders Namespace in the class list|Index]]

They are added to the [[GLItemsList heap|GLOFC_GL4_GLItemsList]] which was constructed as the class was made so they can be cleanly disposed of in ShaderTest_Closed callback. They are given names "COSW" etc to identify them.

### Next we make a texture

``
            items.Add(new GLTexture2D(Properties.Resources.dotted2, SizedInternalFormat.Rgba8), "dotted2");
``

The texture is made with a bitmap taken from project resources, and configured to be 8 bit RGBA. See [[GLOFC.GL4.Textures Namespace in the class list for a list of texture types|Index]]

### Then we make some renderable items

These are objects which are shown to the user.

### First we make a set of lines to show the world space:

``
            GLRenderState lines = GLRenderState.Lines(1);

            // make a set of vertices from the shape factory
            var rs1 = GLShapeObjectFactory.CreateLines(new Vector3(-100, -0, -100), new Vector3(-100, -0, 100), new Vector3(10, 0, 0), 21);

            // make a array of colours for the vertexes (note do not need a full set, the render creator will repeat them automatically)
            var rc1 = new Color4[] { Color.Red, Color.Red, Color.DarkRed, Color.DarkRed };

            // make a render item, indicating type (Lines), vertexes (rs1) and colours (rc1)
            var ri1 = GLRenderableItem.CreateVector4Color4(items, PrimitiveType.Lines, lines, rs1, rc1);

            // add to render list - paint with this shader, and this render
            rObjects.Add(items.Shader("COSW"), ri1);

``

[[GLRenderState|GLOFC_GL4_GLRenderState]] is created, and holds all the switches OpenGL uses to control the render.  These get applied automatically on each render by OFC.  Here we are asking for a render state suitable for lines, with a line width of 1.

Then we create a set of lines into a Vector4 (rs1) from the line factory found in [[GLOFC.GL4.ShapeFactory Namespace in the class list|Index]].

We create a color array to colour the render.

Finally we create a [[renderable item|GLOFC_GL4_GLRenderableItem]] which holds the render draw.  It sets up the [[OpenGL vertex array|GLOFC_GL4_GLVertexArray]], creates [[GL Buffers|GLOFC_GL4_GLBuffer]] to hold the line vertex and color information (a Vector4Color4 set), sets the [[Primitive type|Primitive-Type]], and indicates the render state (rs1) to use during the draw.



The constructor

[This example](https://github.com/Foundation-Classes-For-OpenTK/OFC/blob/master/Tests/TestRender.cs) is the most simplest render.

This is a windows form, consisting of a docked panel called glControlContainer.  This panel will hold the GLControl from OpenTK

### Making the GL Control

The constructor makes a new GLWinFormControl:

```
glwfc = new GLOFC.WinForm.GLWinFormControl(glControlContainer);
```

The OnLoad sets up and constructs the render.

### MatrixCalc

First it creates a [[MatrixCalc|GLOFC_GLMatrixCalc]] and initialises it.

```
matrixcalc = new GLMatrixCalc();                            // must make after GL window is made
matrixcalc.ResizeViewPort(this, glwfc.Size);                // inform matrix calc of window size
matrixcalc.CalculateModelMatrix(new Vector3(0, 0, 0), new Vector2(135, 0), 50, 0);  // set up the positions
matrixcalc.CalculateProjectionMatrix();                     // and set the project matrix
```

This sets up the viewport, and calculates the [model and project matrices](https://learnopengl.com/Getting-started/Coordinate-Systems).

### Next the paint drawback is hooked, which gets called when the GLWinFormControl is ready to paint


```
glwfc.Paint += Draw;    // register for draw
```

### We now GL shaders to use for the render:

```
items.Add(new GLColorShaderWorld(), "COSW");
items.Add(new GLColorShaderObjectTranslation(), "COSOT");
items.Add( new GLTexturedShaderObjectTranslation(),"TEXOT");
```

The shaders are taken from the stock set which ships with OFC, see [[GLOFC.GL4.Shaders Namespace in the class list|GLOFC-Class-List]]

They are added to the [[GLItemsList heap|GLOFC_GL4_GLItemsList]] which was constructed as the class was made so they can be cleanly disposed of in ShaderTest_Closed callback. They are given names "COSW" etc to identify them.

### Next we make a texture

```
items.Add(new GLTexture2D(Properties.Resources.dotted2, SizedInternalFormat.Rgba8), "dotted2");
```

The texture is made with a bitmap taken from project resources, and configured to be 8 bit RGBA. See [[GLOFC.GL4.Textures Namespace in the class list for a list of texture types|GLOFC-Class-List]]

### Then we make some renderable items

These are objects which are shown to the user.

### First we make a set of lines to show the world space:

```
GLRenderState lines = GLRenderState.Lines(1);

// make a set of vertices from the shape factory
var rs1 = GLShapeObjectFactory.CreateLines(new Vector3(-100, -0, -100), new Vector3(-100, -0, 100), new Vector3(10, 0, 0), 21);

// make a array of colours for the vertexes (note do not need a full set, the render creator will repeat them automatically)
var rc1 = new Color4[] { Color.Red, Color.Red, Color.DarkRed, Color.DarkRed };

// make a render item, indicating type (Lines), vertexes (rs1) and colours (rc1)
var ri1 = GLRenderableItem.CreateVector4Color4(items, PrimitiveType.Lines, lines, rs1, rc1);

// add to render list - paint with this shader, and this render
rObjects.Add(items.Shader("COSW"), ri1);  
```

[[GLRenderState|GLOFC_GL4_GLRenderState]] is created, and holds all the switches OpenGL uses to control the render.  These get applied automatically on each render by OFC.  Here we are asking for a render state suitable for lines, with a line width of 1.

Then we create a set of lines into a Vector4 (rs1) from the line factory found in [[GLOFC.GL4.ShapeFactory Namespace in the class list|GLOFC-Class-List]].

We create a color array to colour the render.

Finally we create a [[renderable item|GLOFC_GL4_GLRenderableItem]] which holds the render draw.  It sets up the [[OpenGL vertex array|GLOFC_GL4_GLVertexArray]], creates [[GL Buffers|GLOFC_GL4_GLBuffer]] to hold the line vertex and color information (a Vector4Color4 set), sets the [[Primitive type|Primitive-Type]], and indicates the render state (rs1) to use during the draw.

This render is added to a [[GLRenderProgramSortedList|GLOFC_GL4_GLRenderProgramSortedList]] which holds a list of renders to execute, sorted by shader.

### Then we create more renderable items

```
rObjects.Add(items.Shader("COSW"),
                GLRenderableItem.CreateVector4Color4(items, PrimitiveType.Lines, lines,
                    GLShapeObjectFactory.CreateLines(new Vector3(-100, -0, -100), new Vector3(100, -0, -100), new Vector3(0, 0, 10), 21),
                                        new Color4[] { Color.Red, Color.Red, Color.DarkRed, Color.DarkRed }));
```

Note its compressed into one line.  Now a cube..

```

GLRenderState rc = GLRenderState.Tri();
rc.CullFace = false;

rObjects.Add(items.Shader("COSOT"), "scopen",
            GLRenderableItem.CreateVector4Color4(items, PrimitiveType.Triangles, rc,
                            GLCubeObjectFactory.CreateSolidCubeFromTriangles(5f),
                            new Color4[] { Color4.Red, Color4.Green, Color4.Blue, Color4.White, Color4.Cyan, Color4.Orange },
                            new GLRenderDataTranslationRotation(new Vector3(-10, 0, -10))
            ));
```

The name of the render itself is "scopen".  Renders can be named, for debugging purposes. Note we use a different [[GLRenderState|GLOFC_GL4_GLRenderState]] for triangles.  There are lots of static constructors in this class to create render states for all the GL primitive types.

Finally we create a QUAD:

```
GLRenderState rq = GLRenderState.Quads();

rObjects.Add(items.Shader("TEXOT"),
                        GLRenderableItem.CreateVector4Vector2(items,PrimitiveType.Quads, rq,
                        GLShapeObjectFactory.CreateQuad(5.0f, 5.0f, new Vector3( 0f.Radians(), 0, 0)), GLShapeObjectFactory.TexQuadCW,
                        new GLRenderDataTranslationRotationTexture(items.Tex("dotted2"), new Vector3(0,0,0))
                        ));
```

### We create a uniform block to hold the MatrixCalc

```
items.Add(new GLMatrixCalcUniformBlock(),"MCUB");     // def binding of 0
```

### Painting the render list

The render is set up now. All that is left is to execute the render, when the window wants to be painted:

```
private void Draw(object mc, ulong unused)
{
    //System.Diagnostics.Debug.WriteLine("Draw");

    var mcub = items.Get<GLMatrixCalcUniformBlock>("MCUB");
    mcub.SetFull(matrixcalc);       // need to store the matrixcalc information into the uniform block

    rObjects.Render(glwfc.RenderState, matrixcalc); // execute render
}
```

This stores into the matrix calc uniform block the current MatrixCalc values (static for this render) and then calls Render on the rObjects renderablelist, and throws the renders onto the screen.

You should see two cubes and a texture, with a line grid around them.





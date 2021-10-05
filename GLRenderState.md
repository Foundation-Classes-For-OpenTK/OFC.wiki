The RenderState indicates to the draw what state you want the following GL properties to be in at the render:

```
        public int? PatchSize { get; set; } = null;                 // patches (Geo shaders)
        public float? PointSize { get; set; } = null;               // points
        public bool? PointSprite { get; set; } = null;              // points
        public bool? PointSmooth { get; set; } = null;              // points
        public float? LineWidth { get; set; } = null;               // lines
        public bool? LineSmooth { get; set; } = null;               // lines
        public PolygonMode? PolygonModeFrontAndBack { get; set; } = null;        // triangles/quads
        public bool? PolygonSmooth { get; set; } = null;            // triangles/quads, not normally set
        public bool? CullFace { get; set; } = null;                 // triangles/quads
        public FrontFaceDirection? FrontFace { get; set; } = null;  // triangles/quads

        // Fixed set - these affect all types so are configured to their defaults for normal drawing

        public uint? PrimitiveRestart { get; set; } = null;         // its either null (disabled) or value (enabled). null does not mean don't care.
        public int ClipDistanceEnable { get; set; } = 0;            // set for number of clip/cull distances to enable. 0 means none. 
        public bool DepthTest { get; set; } = true;                 // default on start of Paint draw is ON
        public DepthFunction DepthFunctionMode { get; set; } = DepthFunction.Less;
        public bool WriteDepthBuffer { get; set; } = true;          // default on start of Paint draw is ON
        public bool DepthClamp { get; set; } = false;   
        public bool BlendEnable { get; set; } = true;
        public BlendingFactorSrc BlendSourceRGB { get; set; } = BlendingFactorSrc.SrcAlpha;
        public BlendingFactorDest BlendDestRGB { get; set; } = BlendingFactorDest.OneMinusSrcAlpha;
        public BlendingFactorSrc BlendSourceA { get; set; } = BlendingFactorSrc.SrcAlpha;
        public BlendingFactorDest BlendDestA { get; set; } = BlendingFactorDest.OneMinusSrcAlpha;
        public BlendEquationMode BlendEquationRGB { get; set; } = BlendEquationMode.FuncAdd;
        public BlendEquationMode BlendEquationA { get; set; } = BlendEquationMode.FuncAdd;
        public bool Discard {get;set;} = false;                     // normal not to discard. default on start of draw is OFF

        [System.Flags] public enum ColorMask { Red=1,Green=2,Blue=4,Alpha=8, All=15};
        public ColorMask ColorMasking = ColorMask.Red | ColorMask.Green | ColorMask.Blue | ColorMask.Alpha;

```

The first group is related to the draw type, and is a nullable type.  Its only set up when explicity set.

The second group is common to draws.  

You construct a RenderState object for submission when making a [[Renderable Item|Renderable Item]]

These functions allow access to low level GL functions.

GL Statics are generic to GL as a whole (not specifically for GL4).  Most of these are used by the render state so you don't have to control them manually.

Extensions and HasExtensions is useful to know if your GL has a specific GL extension.
Check is used to verify GL is happy and can be sprinkled around your code to make sure nothing is wrong.

GL Statics:
```
    public static class GLStatics
    {
        public static Dictionary<Type, int> allocatecounts;

        [Conditional("DEBUG")]
        public static void Check([CallerFilePath] string sourceFilePath = "", [CallerLineNumber] int sourceLineNumber = 0);
        public static void ClearBuffer(ClearBufferMask mask);
        public static void ClearDepthBuffer();
        public static void ClearDepthBuffer(int s);
        public static void ClearStencilBuffer();
        public static void ClearStencilBuffer(int s);
        public static void ColorMasks(bool red, bool green, bool blue, bool alpha);
        public static bool EnableDebug(DebugProc p);
        public static string[] Extensions();
        public static void Finish();
        public static void Flush();
        public static IntPtr GetContext();
        public static bool HasExtensions(string s);
        [Conditional("DEBUG")]
        public static void RegisterAllocation(Type t);
        [Conditional("DEBUG")]
        public static void RegisterDeallocation(Type t);
        public static void SetEnable(EnableCap c, bool state);
        [Conditional("DEBUG")]
        public static void VerifyAllDeallocated();
```

These functions relate to GL4.

GL4 specific statics:
```
    public static class GL4Statics
    {
        public static uint DrawElementsRestartValue(DrawElementsType t);
        public static DrawElementsType DrawElementsTypeFromMaxEID(uint eid);
        public static int ElementsPerPixel(PixelFormat pxformatback);
        public static int GetMaxFragmentTextures();
        public static int GetMaxTextureDepth();
        public static int GetMaxUniformBlockSize();
        public static void GetMaxUniformBuffers(out int vertex, out int fragment, out int geo, out int tesscontrol, out int tesseval);
        public static int GetMaxVertexAndFragmentTexturesCombined();
        public static int GetMaxVertexAttribs();
    }
```

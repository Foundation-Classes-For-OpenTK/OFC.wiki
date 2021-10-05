This is a interface class, derived classes of it are called during the binding of a [[GLRenderableItem|GLRenderableItem]] to allow user data (Uniforms etc) to be sent to openGL before the draw.

An example is GLRenderDataTranslationRotation which sets uniform 21 and 22 with information about object rotation.

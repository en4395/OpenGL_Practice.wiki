 - Sounds similar to vertex buffer. 
 - Doesn't exist in other graphics APIs
 - Way to bind vertex buffers with certain layout specifications.

Go back to code: 
```
glEnableVertexAttribArray(0);
glVertexAttribPointer(0, 2 ,GL_FLOAT, GL_FALSE, sizeof(float) * 2, 0);
```

 - `glVertexAttribPointer` specifies the layout of the positions[] array. Every vertex is 2 floats, the stride between vertices is sizeof(float) * 2
 - A vertex array will allow us to bind these specifications to an actual vertex buffer/series of buffers. 
 - When you have several buffers, you need a way to specify which specifications to use.
 - Vertex arrays will bind an array buffer with a layout/specification

Order of calls now: 
1. Bind shader
2. Bind vertex array
3. Bind index buffer
4. Issue draw call

 - Vertex array objects are mandatory! If they are not explicitly created, a default vao will be used. 
 - So we need to explicitly create vertex array objects.

After 
```
if(!glfwInit())
return -1;
```
Add: 
```
glfwWindowInit(GLFW_CONTEXT_VERSION_MAJOR, 3); // Version 3.x
glfwWindowInit(GLFW_CONTEXT_VERSION_MINOR, 3); // Version x.3
glfwWindowInit(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);
```
The core version does not bind a default vertex array, so we need to create that van (vertex array object)

After indices[]

```
unsigned int vao;
glGenVertexArrays(1, &vao);
glBindVertexArray(vao);
```
*Actually, I'd done this from the getgo. I think that Mac uses the core profile (Windows uses compatibility profile by default, I think) so it wasn't binding to a default vertex array*

Now we don't actually need to enableVertexAttribArray & vertexAttribPointer, and we don't need to bind the buffer.  
To prove this fact:
 - After `glUniform4f`  add
```
glBindVertexArray(0);
```
to clear.
 
 - In the while loop, after glUniform4f, 
`glBindVertexArray(vao);`
 - Clearly, the vertex buffer is being bound to the vertex array object
 - This is done up in 
`glVertexAttribPointer(0, 2, ...);` which is bound to the currently bound vao. 
 
 - You could theoretically just bind one default vao and leave it that way for the whole program. 
 - Then you could bind a vertex buffer for every different shape.
 - Or, for every piece of geometry, create vao specify specifications once (bind vertex buffer, enableVertexArray, vertexAttrib), then bind a different vao before each draw call. This way is usually a bit faster.

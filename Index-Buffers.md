 - A triangle has the minimum of number of vertices to build a plane. GPUs tend to use triangles as their rendering primitive.
 - Anything we draw using OpenGL is made up of triangles.
 - To draw a square you need two triangles, so define 6 vertices or 12 positions
 - glBufferData() and glVertexAttribPointer() need to be twice as large
 - glDrawArrays() should take 6 vertices

**Index Buffers**
 - Storing the square's two triangles in the positions array is a waste of space. A square should only need 4 vertices.
 - Index buffers allow you to reuse the same vertices.
 - To make other shapes, you're constantly repeating vertices. Reusing a vertex buffer will make things more efficient 

For the square: 
- Delete duplicate positions in positions array
- Refer to the defined vertices as indices in an indices array
```
unsigned int indices[] = {
0, 1, 2,
2, 3, 0
};
```
That's an index buffer!

After the `glVertexAttribPointer`, add 
```
unsigned int ibo;
glGenBuffers(1, &ibo);
glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, ibo);
glBufferData(GL_ELEMENT_ARRAY_BUFFER, 6*sizeof(unsigned int), indices, GL_STATIC_DRAW);
```

We then need to change our draw call to: 
`glDrawElements(GL_TRIANGLES, 6, GL_UNSIGNED_INT, nullptr);`

Where 6 is number of indices, NOT VERTICES

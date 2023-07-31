- A way to get data from the CPU side of things into a shader. In our square example, we hardcoded the shader. 
- Uniforms are set per draw().
- Attributes are set per vertex.

Modify the fragment shader: 
```
uniform vec4 u_Color;

void main() {
	color = u_Color;
}
```

In the main program, after `glUseProgram(shader);`, add:

```
int location = glGetUniformLocation(shader, "u_Color");
glUniform4f(location, 0.2f, 0.3f, 0.8f, 1.0f); // This writes the color value in the shader
```


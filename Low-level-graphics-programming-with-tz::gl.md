# Summary
Topaz-2 always uses OpenGL as its rendering API. If you're familiar with OpenGL, you should find tz::gl somewhat similar to what you're used to. The API was designed so that it would need minimal changes to become rendering-API-agnostic, hence why there are some minor differences in nomenclature and convention compared to other OpenGL programs.

# Aliases
* `tz::gl::Object` ~= glVertexArray Object (VAO)
* `tz::gl::IBuffer` ~= Generic Buffer Object Interface (Includes VBOs, IBOs, SSBOs, UBOs etc...)
* `tz::gl::Buffer<T>` ~= Various specialisations of IBuffers
* `tz::gl::Frame` ~= FrameBuffer Object (FBO)
* `tz::gl::ShaderProgram` ~= GLSL Shader Program for the GPU
* `tz::gl::Shader` ~= GLSL Shader Component (can be a vertex-shader, fragment-shader etc...)
* `tz::gl::Format` ~= Vertex Attribute

Note: There are often aliases for specific buffer types. For example:

`tz::gl::Buffer<tz::gl::BufferType::Array>` == `tz::gl::VertexBuffer` == `tz::gl::VBO`

# Buffers
Buffers represent various blocks of VRAM. Buffers are specialised for a specific purpose. For example, a `tz::gl::VBO` has a contiguous block of memory available in VRAM which should store vertex data. "Vertex data" is a fairly arbitrary term -- I'm talking 3D positions, texture-coordinates, normals, tangents, bitangents etc...

# Objects
Objects are glorified collections of Buffers. At present, a Buffer can be owned by upto one Object at a time.

Some Buffers require a parent Object to hold it to function properly. Some do not. It is planned to have an additional entry in the inheritance hierarchy to account for this (i.e the creation of some `DependentBuffer` subclass of `IBuffer`). As an example, `tz::gl::VBO`s are expected to have an Object parent, but `tz::gl::SSBO`s need no Object parent to work properly.

# Example: Minimalist Graphics Demo
```cpp
#include "core/core.hpp"
#include "gl/shader.hpp"
#include "gl/shader_compiler.hpp"
#include "gl/object.hpp"
#include "gl/buffer.hpp"

const char *vertexShaderSource = "#version 330 core\n"
    "layout (location = 0) in vec3 aPos;\n"
    "void main()\n"
    "{\n"
    "   gl_Position = vec4(aPos.x, aPos.y, aPos.z, 1.0);\n"
    "}\0";
const char *fragmentShaderSource = "#version 330 core\n"
    "out vec4 FragColor;\n"
    "void main()\n"
    "{\n"
    "   FragColor = vec4(1.0f, 0.5f, 0.2f, 1.0f);\n"
    "}\n\0";

int main()
{
	// Minimalist Graphics Demo.
	tz::core::initialise("Topaz Graphics Demo");
	{
                // No fancy compiler settings, a default compiler will be just fine.
		tz::gl::ShaderCompiler cpl;
		tz::gl::ShaderProgram prg;
                // Load in, compile and link together our miniamlist vertex and fragment shader.
		tz::gl::Shader* vs = prg.emplace(tz::gl::ShaderType::Vertex);
		vs->upload_source(vertexShaderSource);
		tz::gl::Shader* fs = prg.emplace(tz::gl::ShaderType::Fragment);
		fs->upload_source(fragmentShaderSource);

                // Let the compiler do its thing. Avoiding diagnostic checking here (for the sake of simplicity) -- Always check the returned diagnostic for both compile and link invocation!
		cpl.compile(*vs);
		cpl.compile(*fs);
		cpl.link(prg);

		float vertices[] = {
        -0.5f, -0.5f, 0.0f, // left  
         0.5f, -0.5f, 0.0f, // right 
         0.0f,  0.5f, 0.0f  // top   
    	};
		tz::gl::Object o;
		std::size_t vbo_id = o.emplace_buffer<tz::gl::BufferType::Array>();
		tz::gl::VBO* vbo = o.get<tz::gl::BufferType::Array>(vbo_id);

		vbo->bind();
		vbo->resize(sizeof(vertices));
		vbo->send(vertices);

                // Use the predefined format fmt::three_floats to make life super easy here.
		o.format(vbo_id, tz::gl::fmt::three_floats);

		vbo->unbind();
		o.unbind();

		tz::core::IWindow& wnd = tz::core::get().window();
		while(!wnd.is_close_requested())
		{
                        // Without tz::render, this is a slight ball-ache. If you're willing to use tz::render, Devices will make this alot more manageable.
			glClearColor(0.2f, 0.3f, 0.3f, 1.0f);
        	        glClear(GL_COLOR_BUFFER_BIT);
			prg.bind();
			o.bind();
			glDrawArrays(GL_TRIANGLES, 0, 3);

			wnd.update();
			tz::core::update();
		}
	}
	tz::core::terminate();
}
```
# Output
![Topaz Graphics Demo](https://i.imgur.com/H7ean0l.png)
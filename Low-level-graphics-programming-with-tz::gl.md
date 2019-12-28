# Summary
Topaz-2 always uses OpenGL as its rendering API. If you're familiar with OpenGL, you should find tz::gl somewhat similar to what you're used to. The API was designed so that it would need minimal changes to become rendering-API-agnostic, hence why there are some minor differences in nomenclature and convention compared to other OpenGL programs.

# Aliases
* `tz::gl::Object` ~= glVertexArray Object (VAO)
* `tz::gl::IBuffer` ~= Generic Buffer Object Interface (Includes VBOs, IBOs, SSBOs, UBOs etc...)
* `tz::gl::Buffer<T>` ~= Various specialisations of IBuffers

Note: There are often aliases for specific buffer types. For example:

`tz::gl::Buffer<tz::gl::BufferType::Array>` == `tz::gl::VertexBuffer` == `tz::gl::VBO`

# Buffers
Buffers represent various blocks of VRAM. Buffers are specialised for a specific purpose. For example, a `tz::gl::VBO` has a contiguous block of memory available in VRAM which should store vertex data. "Vertex data" is a fairly arbitrary term -- I'm talking 3D positions, texture-coordinates, normals, tangents, bitangents etc...

# Objects
Objects are glorified collections of Buffers. At present, a Buffer can be owned by upto one Object at a time.

Some Buffers require a parent Object to hold it to function properly. Some do not. It is planned to have an additional entry in the inheritance hierarchy to account for this (i.e the creation of some `DependentBuffer` subclass of `IBuffer`). As an example, `tz::gl::VBO`s are expected to have an Object parent, but `tz::gl::SSBO`s need no Object parent to work properly.

# Example
```cpp
#include "gl/object.hpp"

int main()
{
    // tz::gl is initialised here. You cannot use tz::gl before initialisation.
    tz::core::initialise("tz::gl Example");
    {
        // Some vertex data...
        float data[3] = {1.0f, 10.0f, 0.0f};

        // Declare our object that the VertexBuffer needs.
        tz::gl::Object obj;
        // Create a VertexBuffer within the Object, and give us an opaque handle we can use to retrieve the buffer.
        std::size_t vertex_buffer_id = obj.emplace_buffer<tz::gl::BufferType::Array>();
        // Note: These handles are persistent -- They will remain valid for the entire lifetime of the Object unless you erase it. Note that erasing Buffer handle 0 from the Object does not invalidate any of the other Buffers.
        // We can trivially retrieve a pointer to the interface using the opaque handle.
        tz::gl::IBuffer* ibuf = obj[vertex_buffer_id];
        // We can also directly retrieve the concrete type if we know it.
        // Note: If the type is incorrect, this will invoke UB. Don't do this unless the interface doesn't suffice.
        tz::gl::VBO* buf = obj.get<tz::gl::BufferType::Array>(vertex_buffer_id);
        
        buf->resize(3 * sizeof(float));
        // VRAM will now contain the contiguous array {1.0f, 10.0f, 0.0f} and will be visible to DrawCommands using obj.
        buf->send(data);

        // If we bind the buffer normally, we will need to make sure this Object is also bound:
        obj.bind();
        buf->bind();
        // But because we created the Buffer in-place, we can use the opaque-handle to mitigate the risk of the wrong Object being bound:
        obj.bind_child(vertex_buffer_id);
        // The two code fragments are equivalent.
        // The Object can now be referenced in a DrawCommand and invoked to render the data within the buffer.
    }
    tz::core::terminate();
    return 0;
}
```
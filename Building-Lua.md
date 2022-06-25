# Building Lua on windows? Help!

### Lua doesn't natively have any build system for Windows users.
- You can manually build Lua by throwing it in a MSVS project
- Find an open source Windows project for building with MSVS
- Use MinGW64 (see MSYS64) or CLang (LLVM)

### Lua is involved in the 'Preprocessor to alter build' paradigm.
- Define LUA_BUILD_AS_DLL to output a DLL
- Link all the .o .obj files yourself, C# doesn't care as long as syms are present

### Getting all the features of Lua such as compatibility.
- Review the following files for defines
  - lua.h
  - lauxlib.h
  - luaconf.h
  - lualib.h
- Keep in mind, this library hardcodes doubles/int64 for lua_Number/lua_Integer and default define values
Welcome to the Lua.NET wiki!

This page is going to explain the theory of using Lua.NET.

# Preparing to use Lua

1. Your first step is to decide on the version of Lua you are going to use.
2. You will then compile that version of Lua to a dll.
3. DLL naming matters.

Use any version supported. Non-latest patch versions are not supported yet. For example Lua5.1.5 is, but Lua5.1.4 is not, however it may still work. Because DLL function import attributes require a constant to feed into the directive, naming convention for Lua DLLs is in the format of `Lua515.dll`. Simply, `"Lua" + LUA_VERSION_NUM + ".dll"`. The exception is LuaJIT, which outputs Lua51.dll when built. Simply add your Lua DLL in your source tree and dotnet should take care of the rest.

# Using Assembly features

## using static

Each Lua major and minor version supported has its own namespace. Lua51, Lua52, Lua53, LuaJIT. Inside is a Lua class which holds all constants and functions. You can always do `Lua51.Lua.lua_pcall(...)`, however, `using static {namespace}.{class};` floods your namespace with everything static and const found in a class. Using this with Lua.NET is probably very desired, as its more readable and a lot less typing.

```C#
using static Lua51.Lua;

class Program
{
  public static void Main(string[] args)
  {
    IntPtr L = luaL_newstate();
  }
}
```

## using name = type

Because IntPtr is a type that doesn't allow polymorphism, you may rename it by including `using lua_State = IntPtr;` This will cut down confusion. Assemblies have a limitation where this form of 'typedef' isn't propagated, so this is making the best of what we have. While this works for reading the code, in VSCode the IDE will not pick up on this and will still show you IntPtr.

```C#
using static Lua51.Lua;

using lua_State = IntPtr;

class Program
{
  public static void Main(string[] args)
  {
    lua_State L = luaL_newstate();
  }
}
```

## C# and Lua function interop

You will want to pass C# functions into Lua. This is fully supported. The delegate to do so is lua_CFunction `public delegate int lua_CFunction(IntPtr L);` When this function gets called you have the following contract:

1. The return of the passed function must be the amount of returned arguments.
2. L must not be closed/freed.
3. A new stack is formed, you will not have access to anything not passed to this function unless you fetch it yourself.
4. Anything left on the stack that isn't returned will disappear when function returns.

```C#
	public static int stack_dump(lua_State L)
	{
		int i = lua_gettop(L);
		Console.WriteLine("--------------- Stack Dump ----------------");
		while (i > 0)
		{
			int t = lua_type(L, i);
			switch (t)
			{
				case LUA_TNIL:
					Console.WriteLine("{0}:(Nil):`{1}`", i, lua_tostring(L, i));
					break;
				case LUA_TBOOLEAN:
					Console.WriteLine("{0}:(Boolean):`{1}`", i, (lua_toboolean(L, i) == 1 ? "true" : "false"));
					break;
				case LUA_TLIGHTUSERDATA:
					Console.WriteLine("{0}:(LUserdata):`0x{1:X}`", i, lua_topointer(L, i).ToInt64());
					break;
				case LUA_TNUMBER:
					Console.WriteLine("{0}:(Number):`{1}`", i, lua_tonumber(L, i));
					break;
				case LUA_TSTRING:
					Console.WriteLine("{0}:(String):`{1}`", i, lua_tostring(L, i));
					break;
				case LUA_TTABLE:
					Console.WriteLine("{0}:(Table):`0x{1:X}`", i, lua_topointer(L, i).ToInt64());
					break;
				case LUA_TFUNCTION:
					Console.WriteLine("{0}:(Function):`0x{1:X}`", i, lua_topointer(L, i).ToInt64());
					break;
				case LUA_TUSERDATA:
					Console.WriteLine("{0}:(Userdata):`0x{1:X}`", i, lua_topointer(L, i).ToInt64());
					break;
				case LUA_TTHREAD:
					Console.WriteLine("{0}:(Thread):`0x{1:X}`", i, lua_topointer(L, i).ToInt64());
					break;
				default:
					Console.WriteLine("{0}:(Object):{1}:`0x{2:X}", i, lua_typename(L, t), lua_topointer(L, i).ToInt64());
					break;
			}
			i--;
		}
		Console.WriteLine("----------- Stack Dump Finished -----------");
		return 0;
	}
```
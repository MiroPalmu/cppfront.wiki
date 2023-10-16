At the end of my CppCon 2023 talk, I showed debugging Cpp2 in Visual Studio. Several people asked how I set it up. Here's what I did.

Overview:

- Add the `.cpp2` file to the project.
- Tell VS to build that file using a custom build step to invoke cppfront. (I assume you already have cppfront installed.)
- That's it, once it builds the IDE and debugger should just pick up the error messages and debug step through the `.cpp2` file.

## Step by step

### 1. Add the .cpp2 file to the project

In the Solution Explorer, I just right-clicked on Source Files and picked Add to add the file to the project.

![image](https://github.com/hsutter/cppfront/assets/1801526/0be904e4-4222-40bc-85e4-b573d6371d2d)

### 2. Tell VS to build that file using a custom build step to invoke cppfront

For some reason I first had to go into the Project > App Properties menu:

![image](https://github.com/hsutter/cppfront/assets/1801526/ed914752-8498-4e9a-a9bf-2889d734c214)

There, I added a Custom Build Tool:

![image](https://github.com/hsutter/cppfront/assets/1801526/17fa0ab3-8d87-473e-a7d4-57335661dee7)

Then in Solution Explorer I could right-click on the .cpp2 file and select Properties:

![image](https://github.com/hsutter/cppfront/assets/1801526/f8938383-7c92-4959-860d-5f1c2e31d627)

And select the custom build tool there too:

![image](https://github.com/hsutter/cppfront/assets/1801526/c25f206e-f6b5-4e50-ac0f-e77b0a7fb9f6)

Note that I had to also tell it that the custom build tool produced the .cpp file.

Also, be sure to put the /cppfront/include directory on your INCLUDE path, in Solution Explorer right-click the app and select Properties:

![image](https://github.com/hsutter/cppfront/assets/1801526/3d1ee1fc-b098-4318-9ed5-8c2137f7de35)

And add it to the VC++ Directories > Include Directories:

![image](https://github.com/hsutter/cppfront/assets/1801526/866fc2b8-bfca-4568-823b-f0fecfae27f5)

### That's it

That's all I did, and all that was just to invoke cppfront to build.

The IDE just picks up the rest from:
- the cppfront error messages in `filename(line, col)` format which VS recognizes and merges any diagnostic output in the normal Errors window (if your IDE prefers `filename:line:col` just use the cppfront `-format-colon-errors` command line option)
- the `#line` directives cppfront emits in the generated `.cpp` file so the debugger knows to step through the `.cpp2` file (`#line` emission is on by default, but if you choose `-clean-cpp1` these will be suppressed and then the debugger will step through the generated C++ code instead)

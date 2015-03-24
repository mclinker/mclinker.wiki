## Modular Linker
MCLinker is a modular and reusable linking tool. MCLinker can be used as a **linker library**. A set of APIs are provided to achieve the whole linking process.

#### IRBuilder
The linking APIs are collected in IRBuilder in _${MCLinker}/include/mcld/IRBuilder.h_

Below is a simple example. The linker command

       ld.mcld --mtriple="armv7-none-linux-gnueabi" -L/usr/local/lib ./hello.o -lc -o hello.out

is equal to the following series of API calls.

       #include <mcld/Environment.h>
       #include <mcld/Module.h>
       #include <mcld/IRBuilder.h>
       #include <mcld/Linker.h>
       #include <mcld/LinkerConfig.h>
       #include <mcld/LinkerScript.h>


       using namespace mcld;

       /// This example is equal to the command:
       /// ld.mcld --mtriple="armv7-none-linux-gnueabi" -L/usr/local/lib ./hello.o -lc -o hello.out
       int main(int argc, char* argv[]) {
  
         Initialize();
         Linker linker;
         LinkerScript script;
         Module module("hello", script);
  
         // --mtriple="armv7-none-linux-gnueabi"
         LinkerConfig config("armv7-none-linux-gnueabi"); 
  
         linker.emulate(script, config);
 
         // set output type to executable
         config.setCodeGenType(LinkerConfig::Exec);

         // -L/usr/local/lib
         script.directories().insert("/usr/local/lib");  

         IRBuilder builder(module, config);

         // ./hello.o
         builder.ReadInput("hello", "./hello.o");

         // -lc
         builder.ReadInput("c");

         if (linker.link(module, builder)) {
           // -o hello.out
           linker.emit(module, "hello.out"); 
         }

         Finalize();
       }
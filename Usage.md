## Manually

### Compiling the processor
The source file for the processor that exposes the Java loop bodies is located at src/com/lukemerrick/loopbody/processors/LoopExposer.java

To compile this processor and store the binaries in the `bin` folder, run the following command:

    javac -cp lib/spoon.jar src/com/lukemerrick/loopbody/processors/LoopExposer.java -d bin

The code transformation works by running Spoon on your source code file.

To run Spoon, you have to provide both the path to your source files and the qualified name of the processor you want to run on the source files. The binary files for your processor must be in the classpath. If you have compiled the processor and placed the binary files in `bin`, and you wish to run spoon on the `SimpleLoopExample` java files, then you should run the following command:

    java -cp bin:lib/spoon.jar spoon.Launcher \
    -i spoonable_examples/SimpleLoopExample/src \
    -p com.lukemerrick.loopbody.processors.LoopExposer \
    [OPTIONAL: specify output directory] -d exposed

## With a script

### Processing a java program

Run the `process.sh` script with a single parameter that specified the location of the java source files to process. For example:

    ./process.sh spoonable_examples/SimpleLoopExample/src

### Developing the processor

For development of the processor, one can use the `corescript.sh` bash script to compile the processor and run it on example loops in java code using a single command, passing the following three parameters:
1. Fully-qualified name of the processor
2. Path to the java files to be processed
3. Desired location for storing the processed output

For example, to run the processor on the `SimpleLoopExample` and store the processed java files in a folder called `processed_files`, we run the following command:

    ./corescript.sh com.lukemerrick.loopbody.processors.LoopExposer spoonable_examples/SimpleLoopExample/src processed_files

NOTE: The character substitution command used in `corescript.sh` may not be OSX compatible. You can instead use the `alternatecorescript.sh` with the following:

    ./alternatecorescript.sh src/com/lukemerrick/loopbody/processors/LoopExposer.java com.lukemerrick.loopbody.processors.LoopExposer spoonable_examples/SimpleLoopExample/src processed_files
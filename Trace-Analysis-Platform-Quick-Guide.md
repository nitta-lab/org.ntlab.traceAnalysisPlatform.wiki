The Trace Analysis Platform is an Eclipse plug-in that serves as a platform for online and offline dynamic analyses of Java programs. A wide variety of dynamic analysis tools can be developed by extending this plug-in.

***
# Getting Started
1. Installing the Eclipse platform<br>
Since the Trace Analysis Platform is an Eclipse plug-in, first, the Eclipse platform is needed on your machine.
2. Downloads<br>
The latest version of the plug-in is available [here](https://github.com/nitta-lab/org.ntlab.traceAnalysisPlatform/releases).
3. Installing the plug-in<br>
Put the downloaded JAR file into %ECLIPSE_HOME/dropins/plugins folder.

***
# How to Use
1. Launch the Eclipse platform with the plug-in
2. Right-click on a Java Project on the package explorer
3. Choose `Instrumentation` command to instrument the Java project<br><br>
![instrumentation](https://github.com/nitta-lab/org.ntlab.traceAnalysisPlatform/wiki/images/instrumentation.jpg)<br>
<strong>Don't instrument the already instrumented Java project.</strong> Multiple applications of instrumentation to the same project may cause an illegal trace collection. To cancel the previous instrumentation, re-build the project.
4. Run or Debug the instrumented Java project by `Run as`/`Debug as` -> `Java Application with Tracer` command to collect an execution trace<br><br>
![tracecollection](https://github.com/nitta-lab/org.ntlab.traceAnalysisPlatform/wiki/images/tracecollection.jpg)
This is not directly related to eclipse. Just putting it down here to avoid creating a new project/wiki.

:star: :star: :star:  means : Recently updated, well documented, liberal license, etc.

# Java static analysis

## Frameworks
(base on which analysers are built)

### [OPAL](http://www.opal-project.de/)

### [WALA](https://github.com/wala/WALA)

### [JPF](http://babelfish.arc.nasa.gov/trac/jpf)
A framework for building model checkers, and some readily available checkers.

## Analysers

### [Bug picker](http://www.opal-project.de/tools/bugpicker/)  :star: :star: :star:
BugPicker analyzes the control- and data-flow of applications to identify code issues that affect overall quality of the software.

### [IteRace](https://github.com/cos/IteRace) :star: :star: :star:

IteRace is a static race detection tool, described in [this paper](http://publish.illinois.edu/cos/files/2013/08/IteRace-ISSTA-13.pdf).
> Seems better than JChord, with far fewer false positives. See comparison in the paper.

### [Hopper](https://github.com/cuplv/hopper) :star: :star: :star:

### [Chord](http://www.cc.gatech.edu/~naik/chord.html) :star: :star:
> Tends to output many false positives (several tens of thousands, where IteRace only emits one or two)
> On the plus side, it is a framework to write custom analyses, and has an active [discussion group](https://groups.google.com/forum/#!forum/chord-discuss)

### [JOANA](http://pp.ipd.kit.edu/projects/joana/) :star: :star: :star:
JOANA analyses Java programs for security leaks (Information Flow Control, IFC). It guarantees to find all violations of integrity or confidentiality – that is, all leaks which result from illegal information flow within a program.

### [KeshMesh](http://keshmesh.cs.illinois.edu/) :star: :star:
> Good but is not actively maintained right now.

### [Joogie](https://code.google.com/p/joogie/)
Infeasible code detection.

### [Bixie](http://martinschaef.github.io/bixie/)
Inconsistent code detection.

### [Jayhorn](https://github.com/jayhorn/jayhorn)
(not much info available)

### [Keytool](http://www.key-project.org/)
> This was the tool used to find a bug in TimSort in Java and Python. 

## Android specific analysers

### [Droidel](https://github.com/cuplv/droidel)

## Others

### [AJ](https://www.cs.purdue.edu/sss/projects/aj/)
Data centric concurrency control. Requires modifying the Java source that needs to be then translated to pure Java.
> Can't find an executable. Perhaps not public domain.
An automatic inference of required AJ annotations is available with [this tool](https://github.com/osl/atomic-set-inference).

### [JCute](http://osl.cs.illinois.edu/software/jcute/index.html)
The Java Concolic Unit Testing Engine (jCUTE) automatically generates unit tests for Java programs. jCUTE is able to generate test cases that execute many different execution paths in real Java programs.
> Not public domain, but free for non-commerical use.

### [LCT](http://www.researchgate.net/profile/Keijo_Heljanko/publication/228753602_LCT_An_Open_Source_Concolic_Testing_Tool_for_Java_Programs/links/02e7e515df60cb2e5c000000.pdf)
Open source concolic testing tool.

### [Overview of Whiley](http://whiley.org/about/overview/)
It narrates some historical background about extended type checking in Java.

### [Rise4Fun](http://rise4fun.com/)
Collection of various verification tools, formal languages etc. 
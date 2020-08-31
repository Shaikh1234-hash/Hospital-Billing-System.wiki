                                          Javadoc

Installation:
Adding the JDK Javadoc to the NetBeans IDE:
Problem: "No Javadoc found" displays in the Editor Popup window, how do I install documentation?
Solution: Download and install the "Java SE Documentation" files from the Oracle Technology Network.
1.	Download documentation for your Java platform (either JDK 5.0, JDK 6, or JDK 7)
•	http://www.oracle.com/technetwork/java/javase/documentation/jdk8-doc-downloads-2133158.html - JDK 8
•	http://www.oracle.com/technetwork/java/javase/documentation/java-se-7-doc-download-435117.html - JDK 7
•	http://www.oracle.com/technetwork/java/javase/downloads/jdk-6u25-doc-download-355137.html - JDK 6 (current version)
•	http://www.oracle.com/technetwork/java/javase/downloads/index-jdk5-jsp-142662.html - JDK 5.0
2.	Save the file, you do not need to unzip it.
3.	In the NetBeans IDE, go to "Tools > Java Platforms".
4.	Select the platform that you use, and click the Javadoc tab.
5.	Click "Add ZIP/Folder" and browse to where you saved the file, e.g. jdk-6u23-docs.zip, then click "Add ZIP/Folder".
6.	Close the Java Platform Manager.
The Javadoc popup should now work and display more information on the usage of a command.
For JDKs where the Javadoc (src.zip) is on standard place, the NetBeans IDE detects it by default when you add a new platform.
The NetBeans IDE 7.0 supports the URL of the existing online JDK Javadoc.
The JDK Javadoc is preconfigured with URL pointing to a proper online Javadoc (e.g., http://download.oracle.com/javase/7/docs/api/ for JDK 7).

MacOS Platform Specific Info
The Mac OS X JDK installer puts the JDK into the default /Library/Java/JavaVirtualMachines/ folder.
The latest JDK on Mac OS X 10.6 is /Library/Java/JavaVirtualMachines/1.6.0_22-b04-307.jdk.
Below is the list of paths to Javadoc files on the Mac OS X operating system:
•	/Library/Java/JavaVirtualMachines/1.6.0_22-b04-307.jdk/Contents/Home/docs.jar - Javadoc
•	/Library/Java/JavaVirtualMachines/1.6.0_22-b04-307.jdk/Contents/Home/appledocs.jar - Javadoc for Apple specific classes
The NetBeans IDE 7.0 correctly detects the Javadoc files when you add the JDK (/Library/Java/JavaVirtualMachines/1.6.0_22-b04-307.jdk) to the Platform Manager.

Adding Javadoc to a Project
Problem: A NetBeans update breaks the "show Javadoc" links, how do I point the NetBeans to the jar itself?
Solution: Add the existing Javadoc either via the Library Manager or the Project Properties.

Adding Javadoc via the Library Manager
1.	In the NetBeans IDE, go to "Tools > Libraries".
2.	In the Library Manager, choose the Javadoc tab.
3.	Click "Add ZIP/Folder" and browse to where your project Javadoc is located.
4.	Specify the Javadoc ZIP or folder and click "Add ZIP/Folder".
5.	Click "OK" to close the Library Manager.
Adding Javadoc via the Project Properties
1.	In NetBeans IDE, right-click the project and choose Properties from the popup menu.
2.	In the Category list, select Libraries.
3.	In the Compile tab, click the "Add ZIP/Folder" button and browse to where your project Javadoc is located.
4.	Specify the Javadoc ZIP or folder and click "Open".
5.	Click "OK" to close the Project Properties dialog box.

Official Online Documentation
Under Tools > NetBeans Platforms, select a platform. If it does not already have defaulted official Javadoc - for example http://bits.netbeans.org/6.9/javadoc/ - and you have a downloaded platform Javadoc ZIP available (containing Javadoc for all API modules), you may add it here.

Viewing the Added Javadoc
Below is the list of different ways to view the added Javadoc in the NetBeans IDE.

NetBeans IDE Main Menu
•	In the NetBeans IDE main menu, choose "Source > Show Documentation".
•	In the NetBeans IDE main menu, choose "Window > Other > Javadoc".
•	In the NetBeans IDE main menu, choose "Help > Javadoc Index Search".

Key Combinations
•	Ctrl-Shift-Space
•	Shift-F1
Please note that apart from the listed above ways to view the Javadoc there exist several NetBeans IDE features like Navigator, Code Completion, Inspect Members, and Inspect Hierarchy which show the Javadoc.

Troubleshooting
The NetBeans IDE reports a warning when you attempt to add invalid source roots and Javadoc roots (e.g., if there is neither source nor Javadoc inside).




Formatting

General form
The basic formatting of Javadoc blocks is as seen in this example:
/**
 * Multiple lines of Javadoc text are written here,
 * wrapped normally...
 */
public int method(String p1) { ... }
... Or in this single-line example:
/** an especially short bit of Javadoc. */
The basic form is always acceptable. The single-line form may be substituted when the entirety of the Javadoc block (including comment markers) can fit on a single line. Note that this only applies when there are no block tags such as @return.

Paragraphs
One blank line—that is, a line containing only the aligned leading asterisk (*)—appears between paragraphs, and before the group of block tags if present. Each paragraph but the first has <p> immediately before the first word, with no space after.

Block tags
Any of the standard "block tags" that are used appear in the order @param, @return, @throws, @deprecated, and these four types never appear with an empty description. When a block tag doesn't fit on a single line, continuation lines are indented four (or more) spaces from the position of the @.

The summary fragment
Each Javadoc block begins with a brief summary fragment. This fragment is very important: it is the only part of the text that appears in certain contexts such as class and method indexes.
This is a fragment—a noun phrase or verb phrase, not a complete sentence. It does not begin with A {@code Foo} is a..., or this method returns..., nor does it form a complete imperative sentence like Save the record. However, the fragment is capitalized and punctuated as if it were a complete sentence.
Tip: A common mistake is to write simple Javadoc in the form /** @return the customer ID */. This is incorrect, and should be changed to /** Returns the customer ID. */.


Where Javadoc is used
At the minimum, Javadoc is present for every public class, and every public or protected member of such a class, with a few exceptions noted below.
Additional Javadoc content may also be present, as explained in Section 7.3.4, Non-required Javadoc.

Exception: self-explanatory methods
Javadoc is optional for "simple, obvious" methods like getFoo, in cases where there really and truly is nothing else worthwhile to say but "Returns the foo".
Important: it is not appropriate to cite this exception to justify omitting relevant information that a typical reader might need to know. For example, for a method named getCanonicalName, don't omit its documentation (with the rationale that it would say only /** Returns the canonical name. */) if a typical reader may have no idea what the term "canonical name" means!

Exception: overrides
Javadoc is not always present on a method that overrides a super type method.
Non-required Javadoc
Other classes and members have Javadoc as needed or desired.
Whenever an implementation comment would be used to define the overall purpose or behavior of a class or member, that comment is written as Javadoc instead (using /**).
Non-required Javadoc is not strictly required to follow the formatting rules of Sections 7.1.2, 7.1.3, and 7.2, though it is of course recommended.


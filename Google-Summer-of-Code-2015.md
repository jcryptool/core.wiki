# About JCrypTool
JCrypTool (JCT) is the most wide-spread platform independent e-learning program for cryptography and cryptanalysis. It runs under Windows, Mac OS X and Linux. It is supported and used by universities all over the world. JCrypTool is the Java and Eclipse Rich Client Platform (RCP) based cryptography e-learning platform. 

Developed as an open-source project, it enables students, teachers, developers, and anyone else interested in cryptography to apply and analyze cryptographic algorithms in a modern, easy-to-use application. Its aim is to create a new form of e-learning by not just encouraging users to learn about cryptography and apply the algorithms themselves, but also to develop their own cryptographic plug-ins and extend the JCrypTool platform in new directions. JCrypTool already includes a wealth of cryptographic mechanisms including classic, symmetric, and asymmetric encryption, hash functions, analysis tools, visualizations and crypto games.

JCrypTool is bundled with the advanced cryptographic libraries BouncyCastle and FlexiProvider; other libraries can be easily added to the project. FlexiProvider is the initial default provider, but users can freely change to a different default provider. A fall-through functionality searches top-down for an implementation of any given cryptographic algorithm so that even a specialized provider with only a small subset of algorithms can be selected as the default.

The following two lists contain smaller and larger projects for the JCrypTool platform. The first list contains [crypto related project ideas](#crypto-related-projects) (all items starting with a **C** in their ID), the second list [non-crypto related project ideas](#non-crypto-related-projects) (all items starting with a **N** in their ID).

If you have questions or need more information on a possible development task, don't hesitate to post a question in our [developers group](https://groups.google.com/forum/#!forum/jcryptool-developers).

##Specifications
The specifications given for each task are generally not very strict and not very extensive. This is on purpose. The main intention of these lists is to give you some project ideas. You can be creative and develop a solution with fancy cryptographic animations, easy to use wizards and lots of support for the user. Everything is up to you. The only important thing we strongly ask for is full Eclipse 4.x compatibility, which means the usage of Eclipse functionality like SWT and JFace and no deprecated methods.

##Knowledge Prerequisite
Most projects listed below require at least some Eclipse plug-in and RCP development knowledge as well as cryptographic knowledge. This knowledge is of course not required from the beginning, you can learn this while developing your project! What is required from the beginning is Java knowledge and some practical experience developing in this language. What we expect is curiosity and a lot of interest in learning and experimenting with new technologies.

Normally, all JCrypTool plug-ins are available in English and German. In case you don't speak any German we will find somebody else to translate your plug-in. This is why German is an optional requirement most of the time in the following lists.

# Ideas

###[C002] S/MIME & PGP (idea)
A demonstration of the interchangeability of PGP and S/MIME formats. Pre-work for this project is available.

####Required Features
* Plug-in for the Visualization category
* Visualization of the interchangeability of PGP and S/MIME formats

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---

###[C003] S/MIME (idea)
A demonstration of the S/MIME standard for secure e-mail. Pre-work for this project is available.

####Required Features
* Plug-in for the Visualization category
* Visualization of the S/MIME standard for secure e-mail.

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**	

---
	
###[C004] Entropy (idea)
Comprehensive Entropy plug-in for Entropy education (for texts from different languages).

####Required Features
* Plug-in for the Visualization category
* Entropy visualization

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C005] Stream Cipher (idea)
Stream cipher visualization for education.

####Required Features
* Plug-in for the Visualization category
* Stream cipher visualization

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---

###[C006] Side-Channel Attacks (idea)
Design and prevention of side-channel attacks.

####Required Features
* Plug-in for the Visualization category
* Design and prevention of side-channel attacks

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C007] Cube Attack (idea)
New attack idea against symmetric ciphers.

####Required Features
* Plug-in for the Visualization category
* Cube attack visualization

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C008] Steganography (idea)
Visualization of different methods of steganography. This is a complex project which will be split into sub-tasks (issues) with the concrete selected method of steganography.

####Required Features
* Plug-in for the Visualization category
* Visualization of different methods of steganography.

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:**
* **Start:**
* **End:**

---

###[C010] Key Storage (idea)
Develop an alternate password and key storage for non-FlexiProvider algorithms. This is very helpful for users in order to reuse keys linked with different identities. Explore the Eclipse password storage mechanism which may be used to implement this task (preferred solution).

####Required Features
* Password storage solution for the JCrypTool platform
* Use the Eclipse password store if possible

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Basic cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Dominik Schadow
* **Developers:** 
* **Start:**
* **End:**

---

###[C011] Cryptanalysis (idea)
Develop various plug-ins for the analysis of already implemented cipher/protocol/format crypto plug-ins in JCrypTool. This is a complex project which will be split into sub-tasks (issues) with the concrete selected algorithm.

####Required Features
* Plug-in for the Analysis category
* Analysis plug-in for a selected cipher/protocol/format crypto plug-in

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
		
###[C012] Hashes Visualization (idea)
Visualize hash sensitivity similar as done in CrypTool 1.

####Required Features
* Plug-in for the Visualization category
* Visualization of hash sensitivity
* Functionality must include the according functions from CrypTool 1

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Basic Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C015] Rabin Cipher (idea)
Implement and visualize the Rabin public key cipher (1979).

####Required Features
* Plug-in for the Visualization category
* Visualization the Rabin public key cipher

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C016] Screencast English (idea)
Create English screencasts or videos for certain cryptographic operations. Select one plug-in in each crypto category (algorithms, analysis, games, visuals) and show its possibilities in a screencast or a short video. This video/ screencast will be integrated in our portal.

This is a complex project which will be split into sub-tasks (issues) with the concrete selected crypto plug-in.

####Required Features
* English screencast or video for the selected crypto plug-in

####Knowledge Prerequisite
* Basic cryptographic knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C017] Screencast German (idea)
Create German screencasts or videos for certain cryptographic operations. Select one plug-in in each crypto category (algorithms, analysis, games, visuals) and show its possibilities in a screencast or a short video. Output will be integrated in our portal.

This is a complex task which will be split into sub-tasks (issues) with the concrete selected crypto plug-in.

####Required Features
* German screencast or video for the selected crypto plug-in

####Knowledge Prerequisite
* Basic cryptographic knowledge
* German

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C018] Crypto Cheat Sheets English (idea)
Develop English cheat sheets for certain cryptographic operations . Create interactive cheat sheets for one plug-in in each crypto category (algorithms, analysis, games, visuals) and describe the usage of the plug-in.

This is a complex task which will be split into sub-tasks (issues) with the concrete selected crypto plug-in.

####Required Features
* English cheat sheet for the selected crypto plug-in
* Interactivity

####Out of Scope
* General JCrypTool usage must not be explained

####Knowledge Prerequisite
* Basic cryptographic knowledge
* Basic Eclipse plug-in developer knowledge

####Project Data
* **Mentor:** Dominik Schadow
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C019] Crypto Cheat Sheets German (idea)
Develop German cheat sheets for certain cryptographic operations. Create interactive cheat sheets for one plug-in in each crypto category (algorithms, analysis, games, visuals) and describe the usage of the plug-in.

This is a complex task which will be split into sub-tasks (issues) with the concrete selected crypto plug-in.

####Required Features
* German cheat sheet for the selected crypto plug-in
* Interactivity

####Out of Scope
* General JCrypTool usage must not be explained

####Knowledge Prerequisite
* Basic cryptographic knowledge
* Basic Eclipse plug-in developer knowledge
* German

####Project Data
* **Mentor:** Dominik Schadow
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C020] SHA3 Candidates (idea)
Implement and visualize the remaining SHA3 candidates (ECHO, JH and Skein are already available in JCrypTool). This task should extend the created plug-in (org.jcryptool.crypto.modern.sha3) and provide implementations for the other SHA3 candidates. As a hint how an interactive visualization could look like: See the Keccak visualization in CrypTool 2.

####Required Features
* Plug-in for the Visualization category
* Implement and visualize all SHA3 candidates
* Extension of the existing org.jcryptool.crypto.modern.sha3 plug-in

####Optional Features
* German translation of GUI and help files

####Out of Scope
* Implementation of the existing candidates ECHO, JH and Skein

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C021] Steganalysis (idea)
Implement and visualize classic and modern methods of steganalysis.

This is a complex task which will be split into sub-tasks (issues) with the concrete selected method of steganalysis.

####Required Features
* Plug-in for the Visualization category
* Implement and visualize classic and modern methods of steganalysis

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Strong statistical/cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C022] Homomorphic Signatures for Digital Photographs (idea)
Homomorphic signatures for digital photographs.

####Required Features
* Plug-in for the Algorithm category
* Homomorphic signatures for digital photographs

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C023] Comprehensive LFSR Builder (idea)
Implement and visualize the analysis of LFSR algorithms.
The vision is to extended this to a framework which builds more complex ciphers like Trivium from FSR primitives.

####Required Features
* Plug-in for the Visualization category
* Visualization of the analysis of LFSR algorithms

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Strong knowledge of modern symmetric cryptography
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C024] User Help English (idea)
The JCrypTool help, both crypto and user, is by far not complete. This task should extend the English online help in a consistent manner for all build-in functionality. Always describe the theory behind a cryptographic operation, and the way, the user can use the dialogs and its options.

####Required Features
* English online help for JCrypTool functionality

####Optional Features
* Explanation of used cryptography expression in the crypto guide

####Out of Scope
* Developers guide in online help

####Knowledge Prerequisite
* Broad cryptographic knowledge
* Basic Eclipse plug-in developer skills

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C025] User Help German (idea)
The JCrypTool help, both crypto and user, is by far not complete. This task should extend the German online help in a consistent manner for all build-in functionality. Always describe the theory behind a cryptographic operation, and the way the user can use the dialogs and its options.

####Required Features
* German online help for JCrypTool functionality

####Optional Features
* Explanation of used cryptography expression in the crypto guide

####Out of Scope
* Developers guide in online help

####Knowledge Prerequisite
* Broad cryptographic knowledge
* Basic Eclipse plug-in developer skills
* German

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
    
###[C026] Jefferson Wheel / Bazeries Cylinder / M-94 (idea)
Implement and visualize the functionality of the Jefferson wheel.
It would be fine to also implement the classic (cribs, multiple anagramming) and modern cryptanalysis methods against it.

####Required Features
* Plug-in for the Visualization category

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good knowledge on classic cryptography
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C027] Prime number functionality (idea)
Implement the typical functions around primes and for supporting the RSA method, like a prime number test, the generation of primes, the factorization of compound numbers, exponentiation, calculations in fields, ...

####Required Features
* Arbitrary precision functions from existing libraries

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C028] Brute-Force Attack on Modern Symmetric Ciphers (idea)
Brute-force attack on modern symmetric ciphers.

####Required Features
* Offer features like partly given sessionkeys, partly given plaintext parts, ciphertext-only and known-plaintext attacks
* Compare with task #030 (Framework for analyzing modern symmetric ciphers)

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C030] Framework for analyzing modern symmetric ciphers (idea)
The European ECRYPT program has done research on crypto algorithms. A broad collection of tools related to cryptanalysis was [[published|http://www.ecrypt.eu.org/tools]]. The aim is to bundle these and update them within JCT.

####Required Features
* Similar to task #028 (Brute-Force Attack on Modern Symmetric Ciphers)

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C031] Improve classroom fitness (idea)
In the article "The Design and Use of Interactive Visualization Applets for Teaching Ciphers" by Dino Schweitzer and Leemon Baird, presented at the 7th IEEE Workshop on Information Assurance, 2006 the authors evaluate several crypto tools. Despite the relative leading position of CrypTool ("Of the cryptography tools reviewed, perhaps the most comprehensive interactive one is the freeware program CrypTool.") there are several requirements they suggest to make this tool fitting better for teachers and lecturers. The aim is that the visualizations had to be quickly understood in a classroom setting.

####Required Features
* 

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C032] Enlarge the spectrum of classic algorithms offered (idea)
JCrypTool already contains most of the state-of-the-art crypto algorithms. In the area of historical ciphers many are missing. A head start to change this could be incorporating existing Java libraries (like [[http://awr.free.fr|http://awr.free.fr]] or [[http://members.aon.at/cipherclerk|http://members.aon.at/cipherclerk]]).

####Required Features
* Incorporate the existing mechanisms of alphabet sets and command line support.

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good knowledge of classic cryptography
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C033] Factorization framework (idea)
There is a broad set of algorithms to factorize numbers into their primes. These tools like brute-force, Pollard, Lenstra, Quadratic Sieve, General Number Field Sieve are appropriate for different numbers and different resources. The aim is to bring them together and reuse the best tools there (like msieve), however in addition improve the decision which algorithm to choose, avoid wrong results by currently used script.

####Required Features
* Explain the mathematical basics of each algorithm

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Very good knowledge in number theory
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C034] RSA Demonstration (idea)
This plugin should make available all parameters of the RSA cipher: p, q, e, d, m, phi, lcm, adjustable blocksize, different modes of transforming text to numbers. Switch to the factorization algorithms, if only the public parameters are given; switch back to the private view, if m could be factorized.

####Required Features
* Similar to the RSA demonstration in CrypTool 1

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C035] OpenSSL Frontend (idea)
Add another perspective to JCT which acts as GUI for OpenSSL.
All functions of OpenSSL should be offered via menu and navigation bar; all parameters should be accessible so; and the according OpenSSL commandline should be shown too for educational purposes.

####Required Features
* See the stopped project CryptoStudio

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C036] Sage Frontend (idea)
Add another perspective to JCT which acts as GUI for Sage.
Sage is a very powerful open-source computer-algebra system (CAS).

####Required Features
* Make the installation of both packages (JCT and Sage) independent from each other.
* Offer better support than the Sage notebook.

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C037] Hill-Climbing Methods (idea)
Implement various hill-climbing methods with different cost-functions, apply them on different cryptographic problems, and visualize the methods and the results.
This is a complex task which should be split into sub-tasks.

####Required Features
* Graphically show how different parameter sets produce different results.

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C038] SAT Solvers (idea)
SAT solvers may be used as a general tool for cryptanalysis after transferring the cipher algorithm into the CNF form.

####Required Features
* Check which existing libraries are portable or written in Java.

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

---
	
###[C056] Boolean Functions (idea)
Analyze boolean functions (functions that map a boolean vector to another boolean vector) from a cryptographic perspective and develop cryptographic evaluation criteria for block and stream ciphers and for hash functions.

####Required Features
* Check which existing libraries are portable or written in Java.

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Bernhard Esslinger
* **Developers:** 
* **Start:**
* **End:**

##Non-Crypto Related Projects

###[N001] Basic Screencast English (idea)
Create an English screencast or video demonstrating the general functionality/ usage of JCrypTool (should be identical with #003). This video/ screencast will be integrated in our portal.

####Required Features
* English screencast or video demonstrating the general JCrypTool usage

####Out of Scope
* Crypto operations in JCrypTool must not be explained

####Knowledge Prerequisite
* Basic Eclipse knowledge

####Project Data
* **Mentor:** Dominik Schadow
* **Developers:** 
* **Start:**
* **End:**

---

###[N002] Basic Screencast German (idea)
Create an German screencast or video demonstrating the general functionality/ usage of JCrypTool. This video/ screencast will be integrated in our portal.

####Required Features
* German screencast or video demonstrating the general JCrypTool usage

####Out of Scope
* Crypto operations in JCrypTool must not be explained

####Knowledge Prerequisite
* Basic Eclipse knowledge
* German

####Project Data
* **Mentor:** Dominik Schadow
* **Developers:** 
* **Start:**
* **End:**

---

###[N003] XML Editor (idea)
Develop a basic and easy to use XML editor as Eclipse plug-in working in a RCP. Basic operations include syntax completion, syntax coloring, auto-closing of start tags and well-formedness checks with error markers. Consider using the Eclipse XML editor sample template as a start. However, the XML editor must work inside the JCrypTool RCP with limited plug-in dependencies (e.g. there are no IDE related plug-ins available there).

An alternative would be the integration of an existing open source XML editor with license compatibility with JCrypTool (EPL).

####Required Features
* Basic XML editing functionality
* Working in a RCP, with no Eclipse IDE plug-ins available
* Ability to switch between text, hex and XML editors (XML files only)
* New file/ sample file generation for the XML editor
* Basic online help/ context sensitive help

####Optional Features
* German translation of GUI and help files
* Schema or DTD validation functionality
* XML code formatting (pretty print)

####Out of Scope
* A high-end XML editor with full editing functionality or any visualization/ graphical editing like Eclipse VEX

####Knowledge Prerequisite
* Strong Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Dominik Schadow
* **Developers:** 
* **Start:**
* **End:**

---

###[N004] User Feedback (idea)
Develop a plug-in which enables users to send feedback about JCrypTool from inside the RCP. Users should enter a comment and can select a mark for JCrypTool. Besides that, it should be possible to submit a bug report (including a stack trace) with the same functionality.

The messages should preferably been sent to GitHub, or, if that is not possible, to our Google groups (bug reports to developers group, other feedback to users group).

####Required Features
* Feedback mechanism inside JCrypTool in a separate plug-in

####Optional Features
* German translation of GUI and help files

####Knowledge Prerequisite
* Good Java and Eclipse developer plug-in knowledge

####Project Data
* **Mentor:** Dominik Schadow
* **Developers:** 
* **Start:**
* **End:**

---

###[N005] Hudson Build Process (idea)
Set up and document the complete JCrypTool build process on Hudson using the existing Maven/ Tycho configuration. Each plug-in contains a working pom-file; however the integration into Hudson is not working so far. Output must be the executables for all supported platforms (Linux, OS X (Carbon and Cocoa), and Windows) for all architectures (32 and 64 bit, except Carbon only 32 bit) as well as a complete update site (with categories as configured in category.xml (org.jcryptool.releng)).

####Required Features
* Setup Hudson locally on your computer and bring the JCrypTool build to work
* Tycho build must work locally without Hudson (mvn execution in bash)
* Required changes to pom files
* Instructions (wiki) for Hudson setup

####Optional Features
* NSIS integration for Windows executables (setup-32.nsi and setup-64.nsi in org.jcryptool.releng)
* Plug-in signing during build
* About dialog (and some ini-files) update with current release date plus push to Git repository
* Automatic tagging in both Git repositories
* Sonar integration/ check in Hudson build process
* FindBugs integration/ check in Hudson build process
* Checkstyle integration/ check in Hudson build process (with our Checkstyle configuration)
* Automatic upload of build artifacts and update site to our portal (via SFTP)

####Knowledge Prerequisite
* Good Java and Eclipse plug-in developer skills
* Good Hudson knowledge
* Good Maven/ Tycho knowledge

####Project Data
* **Mentor:** Dominik Schadow
* **Developers:** 
* **Start:**
* **End:**

---

###[N010] Automatic Tests (idea)
Explore [Eclipse Jubula](http://www.eclipse.org/jubula/) and provide sample tests to test JCrypTool. These tests should be integrated in the not yet complete Hudson build process.

####Required Features
* Eclipse Jubula for JCrypTool and selected plug-ins (samples)
* A wiki page and JCrypTool help pages with instructions for developers

####Knowledge Prerequisite
* Good Java and Eclipse plug-in developer skills

####Project Data
* **Mentor:** Dominik Schadow
* **Developers:** 
* **Start:**
* **End:**

# Mentors
Dedicated mentors for the Google Summer of Code are
* [Dominik Schadow](https://github.com/dschadow) - Core platform, architecture and development
* [Simon Leischnig](https://github.com/simlei) - Crypto plug-ins, architecture and development
* [Prof. Bernhard Esslinger](https://github.com/be4) - Cryptographic theory and algorithms, UI

More information and support is available directly from the JCrypTool community which you may contact in the [JCrypTool Developers Group](https://groups.google.com/forum/#!forum/jcryptool-developers) or in our IRC channel **#jcryptool** on [freenode](http://freenode.net).
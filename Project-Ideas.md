JCrypTool (JCT) is the most wide-spread platform independent e-learning program for cryptography and cryptanalysis. It runs under Windows, Mac OS X and Linux. It is supported and used by universities all over the world.

The following two lists contain smaller and larger projects for the JCrypTool platform. The first list contains [crypto related project ideas](#crypto-related-projects), the second list [non-crypto related project ideas](#non-crypto-related-projects). Each project is either in status **idea**, **active** or **finished**. 

Even a **finished** project may be extended with new features in a new project. In case you are interested in an **active** project, do not hesitate to [contact](https://groups.google.com/forum/#!forum/jcryptool-developers) us; it might be possible to complete this project together with another team member. Projects with status **idea** are waiting for any interested developer or developers. Please [contact](http://groups.google.com/group/jcryptool-developers) us right away!

Nothing of interest available for you but you do like the JCrypTool project and you want to be a part of it? Feel free to [contact](https://groups.google.com/forum/#!forum/jcryptool-developers) us: We might have some more ideas at an early stage that are not quite ready for our lists here; and of course we are open to any further ideas you might have!

If you have questions or need more information on a possible development task, don't hesitate to post a question in our [developers group](https://groups.google.com/forum/#!forum/jcryptool-developers).

##Proceeding
Please [contact](https://groups.google.com/forum/#!forum/jcryptool-developers) Dominik Schadow or Bernhard Esslinger in case you want to work on a project listed on this page. We will update its status and add your name to the selected task. At the same time, we will create a new entry in one of our issue trackers ([core](https://github.com/jcryptool/core/issues), [crypto](https://github.com/jcryptool/crypto/issues) or [incubator](https://github.com/jcryptool/incubator/issues)), in which you track your progress.

##Specifications
The specifications given for each task are generally not very strict and not very extensive. This is on purpose. The main intention of these lists is to give you some project ideas. You can be creative and develop a solution with fancy cryptographic animations, easy to use wizards and lots of support for the user. Everything is up to you. The only important thing we strongly ask for is full Eclipse 4.x compatibility, which means the usage of Eclipse functionality like SWT and JFace and no deprecated methods.

##Knowledge Prerequisite
Most projects listed below require at least some Eclipse plug-in and RCP development knowledge as well as cryptographic knowledge. This knowledge is of course not required from the beginning, you can learn this while developing your project! What is required from the beginning is Java knowledge and some practical experience developing in this language. What we expect is curiosity and a lot of interest in learning and experimenting with new technologies.

Normally, all JCrypTool plug-ins are available in English and German. In case you don't speak any German we will find somebody else to translate your plug-in. This is why German is an optional requirement most of the time in the following lists.

##Contact Options
More information is available from the JCrypTool community which you may contact in the [JCrypTool Developers Group](https://groups.google.com/forum/#!forum/jcryptool-developers) or in our IRC channel **#jcryptool** on [freenode](http://freenode.net).

##Crypto Related Projects

###[001] XML Security (active)
Integrate the complete XML Security Tools plug-ins into JCrypTool to enable users to sign/verify/encrypt/decrypt XML documents in JCrypTool. The plug-in is already partially integrated in JCrypTool. Sources are included in our crypto repository, containing _org.jcryptool.crypto.xml_ in the project name.

####Required Features
* Plug-in for the Algorithm category
* Integration of all XML Security wizards into the JCrypTool cryptographic extension points
* Usage of the JCrypTool keystore, replace all proprietary keystore functionality in the XML Security Tools 
* Help update to match the new GUI/ functionality
* Context help update to match the new GUI/ functionality

####Optional Features
* German translation of GUI and help files
* Cheat Sheet updates

####Knowledge Prerequisite
* Basic cryptographic knowledge
* Good Java and Eclipse developer plug-in knowledge
* English

####Project Data
* **Mentor:** Dominik Schadow
* **Developers:** Dominik Schadow
* **Start:** 05/2011
* **End:**

<table>
	<tr>
		<th>#</th>
		<th>Project</th>
		<th>Mentor</th>
		<th>Developed By</th>
		<th>Start</th>
		<th>End</th>
		<th>Status</th>
	</tr>
	<tr>
		<td>002</td>
		<td><strong>Console View</strong><br>
		Command line interface for crypto functionality</td>
		<td>Dominik Schadow</td>
		<td>Dominik Schadow</td>
		<td>05/2009</td>
		<td>01/2010</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>003</td>
		<td><strong>Actions View</strong><br>
		Action history view with replay functionality (like a macro recorder) for all algorithm operations (classic and modern)</td>
		<td>Dominik Schadow</td>
		<td>Dominik Schadow</td>
		<td>04/2009</td>
		<td>01/2010</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>004</td>
		<td><strong>Key Exchange</strong><br>
		An implementation of pairing based multi-partite key exchange protocols</td>
		<td>Bernhard Esslinger</td>
		<td>Cristina Onete, TU Eindhoven</td>
		<td>09/2008</td>
		<td>03/2009</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>005</td>
		<td><strong>Visualization</strong><br>
		Visualization of classic algorithms and its analysis</td>
		<td>Bernhard Esslinger</td>
		<td>Simon Leischnig</td>
		<td>09/2008</td>
		<td>12/2009</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>006</td>
		<td><strong>[[S/MIME & PGP|Project - SMIME & PGP]]</strong><br>
		A demonstration of the interchangeability of PGP and S/MIME formats. Pre-work for this project is available.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>007</td>
		<td><strong>[[S/MIME|Project - SMIME]]</strong><br>
		A demonstration of the S/MIME standard for secure e-mail. Pre-work for this project is available.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			basic Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>008</td>
		<td><strong>NumberShark</strong><br>
		Educational game for pupils</td>
		<td>Bernhard Esslinger</td>
		<td>Johannes Späth</td>
		<td>08/2008</td>
		<td>12/2008</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>009</td>
		<td><strong>Zero-Knowledge</strong><br>
		A visualization of zero-knowledge proofs</td>
		<td>Bernhard Esslinger</td>
		<td>David Hetzl</td>
		<td>04/2008</td>
		<td>05/2008</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>010</td>
		<td><strong>ACO Algorithm</strong><br>
		A visualization of the ACO algorithm for cryptanalysis of simple transposition algorithms.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>finished</td>
	</tr>
	<tr>
		<td>011</td>
		<td><strong>[[Huffman Code|Project - Huffman Code]]</strong><br>
		A visualization of Huffman codes.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td>Miray Cetin</td>
		<td>10/2013</td>
		<td>01/2014</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>012</td>
		<td><strong>[[Entropy|Project - Entropy]]</strong><br>
		Comprehensive entropy plug-in for entropy education and entropy application in cryptanalysis (for texts from different languages). Pre-work for this project is available.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>013</td>
		<td><strong>Dragon Cipher</strong><br>
		Implementation for this modern symmetric cipher</td>
		<td>Bernhard Esslinger</td>
		<td>[[QUT, Brisbane|http://www.qut.edu.au/]]</td>
		<td>09/2008</td>
		<td>02/2009</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>014</td>
		<td><strong>LFSR Cipher</strong><br>
		Implementation for this modern symmetric cipher</td>
		<td>Bernhard Esslinger</td>
		<td>[[QUT, Brisbane|http://www.qut.edu.au/]]</td>
		<td>09/2008</td>
		<td>02/2009</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>015</td>
		<td><strong>Stream Cipher</strong><br>
		Concept/Design study: Stream cipher for education</td>
		<td>Bernhard Esslinger</td>
		<td>Christian Wagner, Uni MA</td>
		<td>11/2008</td>
		<td>03/2009</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>016</td>
		<td><strong>[[Stream Cipher|Project - Stream Cipher]]</strong><br>
		Stream cipher visualization for education.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>017</td>
		<td><strong>[[Side-Channel Attacks|Project - Side-Channel Attacks]]</strong><br>
		Design and prevention of side-channel attacks.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>018</td>
		<td><strong>SHA3</strong><br>
		Implement three of the SHA-3 proposals: ECHO, JH and Skein<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English/ German</td>
		<td>Bernhard Esslinger</td>
		<td>[[FH Oberösterreich|http://www.fh-ooe.at/fh-oberoesterreich]]</td>
		<td>10/2009</td>
		<td>03/2010</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>019</td>
		<td><strong>[[Cube Attack|Project - Cube Attack]]</strong><br>
		New attack idea against symmetric ciphers. Pre-work for this project is available.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>020</td>
		<td><strong>[[Steganography|Project - Steganography]]</strong><br>
		Visualization of different methods of steganography.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>021</td>
		<td><strong>Admin tool for an automatic metadata update of the integrated Bouncy Castle API</strong><br>
Currently the crypto service providers FlexiProvider (FP) and Bouncy Castle (BC) are used in JCT. Only for FP versions JCT has the feature to automatically adopt its offered functions when updating the shipped FlexiProvider plug-in. The reason is, that only FP describes its functions in special metadata which is extracted into an XML file which is used at runtime by JCT. This keeps the JCrypTool program up-to-date dynamically when a new FP library is released and the corresponding JCrypTool updated with it (this means that JCT will adapt its menus and the dynamic wizards in the function-centric view to always match a new FP version).

An important task for JCT and for BC will be to maintain such metadata in BC and implement an admin tool for BC, as BC will be the default crypto provider for JCT in the future. The admin tool may be an Eclipse IDE plug-in or a command line tool which is not intended to be shipped to the end-user, it is an internal tool for the JCT developers.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java (and Eclipse plug-in) developer skills, English</td>
		<td>Dominik Schadow</td>
		<td>[[TU Darmstadt|http://www.tu-darmstadt.de]]</td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>022</td>
		<td><strong>[[Key Storage|Project - Key Storage]]</strong><br>
		Alternate password storage for non-FlexiProvider algorithms.<br>
		<strong>Knowledge prerequisite:</strong> basic cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Dominik Schadow</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>023</td>
		<td><strong>[[Cryptanalysis|Project - Cryptanalysis]]</strong><br>
		Various tools for analysis of already implemented ciphers/protocols/formats.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>024</td>
		<td><strong>Grille Cipher</strong><br>
		Visualization of the grille cipher (Fleissner Schablone)</td>
		<td>Bernhard Esslinger</td>
		<td>Patricia Quellmalz</td>
		<td>03/2009</td>
		<td></td>
		<td>finished</td>
	</tr>
	<tr>
		<td>025</td>
		<td><strong>[[Hashes Visualization|Project - Hashes Visualization]]</strong><br>
		Visualize hash sensitivity (analogue to CrypTool 1).<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>026</td>
		<td><strong>[[Certificate Validity|Project - Certificate Validity]]</strong><br>
		Visualize the certificate validity models (shell and chain). Pre-work for this project is available.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>027</td>
		<td><strong>[[Knapsack Cipher|Project - Knapsack Cipher]]</strong><br>
		Implement and visualize the knapsack problem (Merkle-Hellman knapsack cipher and the according attacks).<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>028</td>
		<td><strong>[[Rabin Cipher|Project - Rabin Cipher]]</strong><br>
		Implement and visualize the Rabin public key cipher (1979).<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>029</td>
		<td><strong>Text Filter/Transform</strong><br>
		Implement a general dialog to filter and transform a text document (e.g. before encrypting it)</td>
		<td>Dominik Schadow</td>
		<td>Simon Leischnig</td>
		<td>03/2009</td>
		<td>12/2009</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>030</td>
		<td><strong>Text Filter/Transform</strong><br>
		Improving the classic algorithms, e. g. by implementing the transformation page as a core part of the wizards</td>
		<td>Dominik Schadow</td>
		<td>Simon Leischnig</td>
		<td>09/2009</td>
		<td>12/2009</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>031</td>
		<td><strong>[[Screencast English|Project - Screencast English]]</strong><br>
		Create English screencasts or videos for certain cryptographic operations (should be identical with #032). Select one plug-in in each crypto category (algorithms, analysis, games, visuals) and show its possibilities in a screencast or a short video. Output will be integrated in our portal.<br>
		<strong>Knowledge prerequisite:</strong> Basic cryptographic knowledge, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>032</td>
		<td><strong>[[Screencast German|Project - Screencast German]]</strong><br>
		Create German screencasts or videos for certain cryptographic operations (should be identical with #031). Select one plug-in in each crypto category (algorithms, analysis, games, visuals) and show its possibilities in a screencast or a short video. Output will be integrated in our portal.<br>
		<strong>Knowledge prerequisite:</strong> Basic cryptographic knowledge, German</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>033</td>
		<td><strong>[[Crypto Cheat Sheets English|Project - Crypto Cheat Sheets English]]</strong><br>
		Develop English cheat sheets for certain cryptographic operations (must be identical with #034). Create interactive cheat sheets for one plug-in in each crypto category (algorithms, analysis, games, visuals) and describe the usage of the plug-in.<br>
		<strong>Knowledge prerequisite:</strong> basic cryptographic knowledge,
			basic Eclipse plug-in developer knowledge, English</td>
		<td>Dominik Schadow</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>034</td>
		<td><strong>[[Crypto Cheat Sheets German|Project - Crypto Cheat Sheets German]]</strong><br>
		Develop German cheat sheets for certain cryptographic operations (must be identical with #033). Create interactive cheat sheets for one plug-in in each crypto category (algorithms, analysis, games, visuals) and describe the usage of the plug-in.<br>
		<strong>Knowledge prerequisite:</strong> basic cryptographic knowledge,
			basic Eclipse plug-in developer knowledge, German</td>
		<td>Dominik Schadow</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>035</td>
		<td><strong>[[Digital Signature Visualization|Project - Digital Signature Visualization]]</strong><br>
		Develop a digital signature visualization plug-in to fully visualize the generation process of a digital signature.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Eckehard Hermann</td>
		<td>[[FH Oberösterreich|http://www.fh-ooe.at/fh-oberoesterreich]]</td>
		<td>03/2013</td>
		<td>08/2013</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>036</td>
		<td><strong>Viterbi Visualization</strong><br>
		Implement a visualization of the Viterbi algorithm.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English/ German</td>
		<td>Eckehard Hermann</td>
		<td>[[FH Oberösterreich|http://www.fh-ooe.at/fh-oberoesterreich]]</td>
		<td>10/2010</td>
		<td>05/2011</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>037</td>
		<td><strong>[[SHA3 Candidates|Project - SHA3 Candidates]]</strong><br>
		Implement and visualize all SHA3 candidates. #018 already implemented three of them; this task 	should extend the created plug-in and provide implementations for the other SHA3 candidates.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>038</td>
		<td><strong>[[Steganalysis|Project - Steganalysis]]</strong><br>
		Implement and visualize classic and modern methods of steganalysis.<br>
		<strong>Knowledge prerequisite:</strong> strong
			statistical/cryptographic knowledge, good Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>039</td>
		<td><strong>[[Homomorphic Signatures for Digital Photographs|Project - Homomorphic Signatures for Digital Photographs]]</strong><br>
		Homomorphic signatures for digital photographs.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>040</td>
		<td><strong>[[Comprehensive LFSR Builder|Project - Comprehensive LFSR Builder]]</strong><br>
		Implement and visualize the analysis of LFSR algorithms.<br>
		<strong>Knowledge prerequisite:</strong> strong knowledge of modern
			symmetric cryptography, good Java and Eclipse plug-in
			developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>041</td>
		<td><strong>[[User Help English|Project - User Help English]]</strong><br>
		Extend the English online help in a consistent manner for all build-in functionality. Always describe the theory behind a cryptographic operation, and the way, the user can use the dialogs and its options. Must be identical with #042.<br>
		<strong>Knowledge prerequisite:</strong> broad cryptographic knowledge,
			basic Eclipse plug-in developer skills, English</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>042</td>
		<td><strong>[[User Help German|Project - User Help German]]</strong><br>
		Extend the German online help in a consistent manner for all build-in functionality. Always describe the theory behind a cryptographic operation, and the way, the user can use the dialogs and its options. Must be
			identical with #041.<br>
		<strong>Knowledge prerequisite:</strong> broad cryptographic knowledge,
			basic Eclipse plug-in developer skills, German</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
    </tr>
	<tr>
		<td>043</td>
		<td><strong>Jefferson Wheel</strong><br>
		</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
    </tr>
	<tr>
		<td>044</td>
		<td><strong>Verifiable Secret Sharing</strong><br>
		Verifiable Secret Sharing is a secret sharing algorithm for sharing a secret. The secret is distributed in a way that every person receives a unique part of the secret.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English/ German</td>
		<td>Eckehard Hermann</td>
		<td>[[FH Oberösterreich|http://www.fh-ooe.at/fh-oberoesterreich]]</td>
		<td>10/2011</td>
		<td>02/2012</td>
		<td>finished</td>
    </tr>
	<tr>
		<td>045</td>
		<td><strong>Prime number functionality</strong><br>
		Implement the typical functions around primes and for supporting the RSA method, like a prime number test, the generation of primes, the factorization of compound numbers, ...<br>
		<strong>Knowledge prerequisite:</strong> broad cryptographic knowledge,
			basic Eclipse plug-in developer skills, English/ German</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
    </tr>
    <tr>
		<td>046</td>
		<td><strong>SSL/TLS Visualization</strong><br>
		Visualization of the SSL/TLS protocols.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English/ German</td>
		<td>Eckehard Hermann</td>
		<td>[[FH Oberösterreich|http://www.fh-ooe.at/campus-hagenberg]]</td>
		<td>10/2013</td>
		<td></td>
		<td>active</td>
    </tr>
    <tr>
		<td>047</td>
		<td><strong>Digital Signature Verification Visualization</strong><br>
		Visualization of the Digital Signature Verification.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English/ German</td>
		<td>Eckehard Hermann</td>
		<td>[[FH Oberösterreich|http://www.fh-ooe.at/campus-hagenberg]]</td>
		<td>10/2013</td>
		<td></td>
		<td>active</td>
    </tr>
    <tr>
		<td>048</td>
		<td><strong>Divider Game</strong><br>
		Implementation of the divider game.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English/ German</td>
		<td>Bernhard Esslinger</td>
		<td>Sebastian Roland</td>
		<td>10/2013</td>
		<td></td>
		<td>active</td>
    </tr>
    <tr>
		<td>049</td>
		<td><strong>Brute-Force Attack on Modern Symmetric Ciphers</strong><br>
		Brute-Force Attack on Modern Symmetric Ciphers.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English/ German</td>
		<td>Bernhard Esslinger</td>
		<td>Matthias Walthart</td>
		<td>10/2013</td>
		<td></td>
		<td>active</td>
    </tr>
    <tr>
		<td>050</td>
		<td><strong>N-Gram Analysis</strong><br>
		N-Gram Analysis to Determine the Origin of a Text.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English/ German</td>
		<td>Bernhard Esslinger</td>
		<td>Dmitrijs Abalenkovs</td>
		<td>10/2013</td>
		<td></td>
		<td>active</td>
    </tr>
    <tr>
		<td>051</td>
		<td><strong>Framework for analyzing modern symmetric ciphers</strong><br>
		The European ECRYPT program has done research on crypto algorithms. A broad collection of tools related to cryptanalysis was [[published|http://www.ecrypt.eu.org/tools]]. The aim is to bundle these and update them within JCT.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English/ German</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
    </tr>
    <tr>
		<td>052</td>
		<td><strong>Improve classroom fitness</strong><br>
		In the article "The Design and Use of Interactive Visualization Applets for Teaching Ciphers" by Dino Schweitzer and Leemon Baird, presented at the 7th IEEE Workshop on Information Assurance, 2006 the authors evaluate several crypto tools. Despite the relative leading position of CrypTool ("Of the cryptography tools reviewed, perhaps the most comprehensive interactive one is the freeware program CrypTool.") there are several requirements they suggest to make this tool fitting better for teachers and lecturers. The aim is that the visualizations had to be quickly understood in a classroom setting.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English/ German</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
    </tr>
    <tr>
		<td>053</td>
		<td><strong>Enlarge the spectrum of algorithms offered</strong><br>
		JCrypTool already contains most or all of the state-of-the-art crypto algorithms. In the area of historical ciphers many are missing. A head start to change this could be incorporating existing Java libraries (like [[http://awr.free.fr|http://awr.free.fr]] or [[http://members.aon.at/cipherclerk|http://members.aon.at/cipherclerk]]).<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English/ German</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
    </tr>
    <tr>
		<td>054</td>
		<td><strong>Factorization framework</strong><br>
		There is a broad set of algorithms to factorize numbers into their primes. These tools like brute-force, Pollard, Lenstra, Quadratic Sieve, General Number Field Sieve are appropriate for different numbers and given ressources. The aim is to bring them together and reuse the best tools there (like msieve), however in addition improve the decesion which algorithm to choose, avoid wrong results by currently used script.<br>
		<strong>Knowledge prerequisite:</strong> good cryptographic knowledge,
			good Java and Eclipse plug-in developer skills, English/ German</td>
		<td>Bernhard Esslinger</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
    </tr>
</table>

##Non-Crypto Related Projects

<table>
	<tr>
		<th>#</th>
		<th>Project</th>
		<th>Mentor</th>
		<th>Developed By</th>
		<th>Start</th>
		<th>End</th>
		<th>Status</th>
	</tr>
	<tr>
		<td>001</td>
		<td><strong>Language Switch</strong><br>
			Changing of the national language within JCrypTool (with automatic restart)</td>
		<td>Dominik Schadow</td>
		<td>Thomas Wiese</td>
		<td>08/2009</td>
		<td>08/2009</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>002</td>
		<td><strong>[[Basic Screencast English|Project - Basic Screencast English]]</strong><br>
		Create an English screencast or video demonstrating the 	general functionality/ usage of JCrypTool (should be identical with #003). Output will be integrated in our portal.<br>
		<strong>Knowledge prerequisite:</strong> Basic Eclipse knowledge, English</td>
		<td>Dominik Schadow</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>003</td>
		<td><strong>[[Basic Screencast German|Project - Basic Screencast German]]</strong><br>
		Create a German screencast or video demonstrating the general functionality/ usage of JCrypTool (should be identical with #002). Output will be integrated in our portal.<br>
		<strong>Knowledge prerequisite:</strong> Basic Eclipse knowledge, German</td>
		<td>Dominik Schadow</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>004</td>
		<td><strong>[[Hex Editor|Project - Hex Editor]]</strong><br>
		Integrate the Eclipse Hex Editor Plugin (EHEP) into the JCrypTool RCP and replace the existing Hex editor plug-in.<br>
		<strong>Knowledge prerequisite:</strong> Good Java and Eclipse plug-in developer skills, English</td>
		<td>Dominik Schadow</td>
		<td>Anatoli Barski</td>
		<td>11/2012</td>
		<td>11/2012</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>005</td>
		<td><strong>[[XML Editor|Project - XML Editor]]</strong><br>
		Develop a basic XML editor as Eclipse plug-in working in a RCP.<br>
		<strong>Knowledge prerequisite:</strong> strong Java and Eclipse plug-in developer skills, English</td>
		<td>Dominik Schadow</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>006</td>
		<td><strong>[[User Feedback|Project - User Feedback]]</strong><br>
		Develop a plug-in which enables users to send feedback for JCrypTool from inside the RCP. Users should enter a comment and can select a mark for JCrypTool. Besides that it should be possible to submit a bug report (including a stack trace) with the same functionality.<br>
			<strong>Knowledge prerequisite:</strong> good Java and Eclipse plug-in developer skills, English</td>
		<td>Dominik Schadow</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>007</td>
		<td><strong>[[Eclipse e4 Migration Test|Project - Eclipse e4 Migration Test]]</strong><br>
		Do a test migration of the complete JCrypTool platform to Eclipse e4 (latest 4.3 release). Document all changes required to make JCrypTool compile and run under the new Eclipse version.<br>
			<strong>Knowledge prerequisite:</strong> strong Java and Eclipse plug-in developer skills, English</td>
		<td>Dominik Schadow</td>
		<td>Anatoli Barski</td>
		<td>07/2013</td>
		<td>09/2013</td>
		<td>finished</td>
	</tr>
	<tr>
		<td>008</td>
		<td><strong>[[Hudson Build Process|Project - Hudson Build Process]]</strong><br>
		Set up and document the complete JCrypTool build process on Hudson using the existing
			Maven/ Tycho configuration.<br>
			<strong>Knowledge prerequisite:</strong> good Java and Eclipse plug-in developer skills, good Hudson knowledge, good Maven/ Tycho knowledge, English</td>
		<td>Dominik Schadow</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>009</td>
		<td><strong>[[Automatic Update Check|Project - Automatic Update Check]]</strong><br>
		Configure the JCrypTool update manager to check for updates once a month.<br>
			<strong>Knowledge prerequisite:</strong> good Java and Eclipse plug-in developer skills, English</td>
		<td>Dominik Schadow</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
	<tr>
		<td>010</td>		
		<td><strong>[[Automatic Tests|Project - Automatic Tests]]</strong><br>
		Explore Eclipse Jubula and provide sample tests to test JCrypTool. These tests should be integrated in the not yet complete Hudson build process.<br>
			<strong>Knowledge prerequisite:</strong> Good Java and Eclipse plug-in developer skills, English</td>
		<td>Dominik Schadow</td>
		<td></td>
		<td></td>
		<td></td>
		<td>idea</td>
	</tr>
</table>
# About JCrypTool
JCrypTool (JCT) is the most wide-spread, platform-independent e-learning program for cryptography and cryptanalysis. It runs under Windows, Mac OS X, and Linux. JCT is supported and used by universities all over the world. JCrypTool is based on Java and the Eclipse Rich Client Platform (RCP). 

Developed as an open-source project, it enables students, teachers, developers, and anyone else interested in cryptography to apply and analyze cryptographic algorithms in a modern, easy-to-use application. Its aim is to create a new form of e-learning by not just encouraging users to learn about cryptography and apply the algorithms themselves, but also to develop their own cryptographic plug-ins and extend the JCrypTool platform in new directions. JCrypTool already includes a wealth of cryptographic mechanisms including classic, symmetric, and asymmetric encryption, hash functions, analysis tools, visualizations and crypto related games.

JCrypTool is bundled with the cryptographic libraries Bouncy Castle and FlexiProvider; other libraries can easily be added to the project. FlexiProvider is the initial default provider, but users can freely change to a different default provider. A fall-through functionality searches top-down for an implementation of any given cryptographic algorithm so that even a specialized provider with only a small subset of algorithms can be selected as the default.

The following two lists contain smaller and larger projects for the JCrypTool platform with open tasks. The first list contains [crypto related project ideas](#crypto-related-projects) (all items starting with a **C** in their ID), the second list [non-crypto related project ideas](#non-crypto-related-projects) (all items starting with a **N** in their ID).

If you have questions or need more information on a possible development task, don't hesitate to post a question in our [developers group](https://groups.google.com/forum/#!forum/jcryptool-developers).

##Specifications
The specifications given for each task are generally not very strict and not very extensive. This is on purpose. The main intention of these lists is to give you some project ideas. You can be creative and develop a solution with fancy cryptographic animations, easy to use wizards and lots of support for the user. Everything is up to you. The only important thing we strongly ask for is full Eclipse 4.x compatibility, which means the usage of Eclipse functionality like SWT and JFace and no deprecated methods.

##Knowledge Prerequisite
Most projects listed below require at least some Eclipse plug-in and RCP development knowledge as well as cryptographic knowledge. This knowledge is of course not required from the beginning, you can learn this while developing your project! Required from the beginning is Java knowledge and some practical experience developing in this language and using the GitHub repository. What we expect is curiosity and a lot of interest in learning and experimenting with new technologies.

Normally, all JCrypTool plug-ins are available in English and German. In case you don't speak any German we will find somebody else to translate your plug-in. This is why German is an optional requirement most of the time in the following two lists.

# Project Ideas

##List 1: Crypto Related Projects

##List 2: Non-Crypto Related Projects

# Mentors
Dedicated mentors for Google Summer of Code are
* [Dominik Schadow](https://github.com/dschadow) - Core platform, architecture and development
* [Simon Leischnig](https://github.com/simlei) - Crypto plug-ins, architecture and development
* [Prof. Bernhard Esslinger](https://github.com/be4) - Cryptographic theory and algorithms, UI, project management

More information and support is available directly from the JCrypTool community which you may contact in the [JCrypTool Developers Group](https://groups.google.com/forum/#!forum/jcryptool-developers) or in our IRC channel [jcryptool](https://webchat.freenode.net/?channels=%23jcryptool) on [freenode](http://freenode.net).
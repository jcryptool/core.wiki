#Release Information for Release Candidate 7

**Release version:** Release Candidate 7 (version 0.9.8)

**Release date:** xx.xx.2012

This final release candidate completes different features and fixes known bugs. End user documentation (online help) is updated and finalized to match the usage of our latest release candidate.

##Requirements
In order to be a part of JCrypTool 1.0.0, a plug-in must fulfill the following requirements:
* German and English GUI
* German and English help
* German and English context sensitive help is optional but strongly recommended
* And of course no critical bugs. 

This [crypto plug-in list](Releases-1.0.0-Crypto-Plug-ins) shows the plug-ins **not** fulfilling the requirements.

##New or Enhanced Features
###Core
* Show help via F1 on active menu item (27)
* Replace the currently used HEX editor with the Eclipse Hex Editor Plugin (37)
* BouncyCastle 1.48 integration (51)

###Plug-ins
* New visualization plug-in **Extended RSA** by Christoph Schnepf und Patrick Zillner

##Bugfixes
###Core
* McEliece with the default key parameters checked doesn't work (3)
* Functional perspective: key pair export fails (32)
* Usefull names for online help bookmarks (36)

###Plug-ins
* Ant Colony Optimization: Add online help (English) (54)
* Chinese Remainder Theorem: F1 does not link to the existing help pages (55)
* Extended Euclidean: Help updates (59)
* Kleptography: Help not linked via F1 (61)
* Vigenère Breaker: The first opened editor window is always used as input
Edit (72), fix provided by Albert Veli
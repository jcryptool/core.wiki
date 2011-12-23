#Release Information for Release Candidate 5

**Release version:** Release Candidate 5 (version 0.9.5)
**Release date:** December 29th, 2011

This release candidate completes different features and fixes known bugs. End user documentation (online help) is updated and extended to match the usage of our latest release candidate.
Since this release was partly developed against SourceForge and GitHub, the following list contains references to both tracking systems. Tracker references with seven
digits reference our old SourceForge trackers and are not maintained any more.

##New or Enhanced Features
###Core
* Update plug-in dependencies to Eclipse 3.7.1 (11)
* Update FlexiProvider to 1.7.0p3 (12)
* Integrate Bouncy Castle 1.46 (3197753)
* Migrate all plug-ins to Java 1.6 (3316122)
* Human-readable display of keys (3086599)
* Add Start icon to all welcome pages (18)

###Plug-ins
* New visualization plug-in: DES
* New visualization plug-in: Homomorphic Encryption
* New visualization plug-in: Viterbi
* New algorithm plug-in: XML Security Tools

##Bugfixes
###Core
* Operations view: double click should expand entries (3130622)
* Keystore view: double click should expand entries (3130619)
* FlexiProvider: Algorithm gives no response (2997020)
* FlexiProvider: Import of keys not working (2430656)
* Hex editor creates unnecessary temp files (3316693)
* Decryption of FlexiProvider algorithms fails (3316125)
* RSA Cryptosystem: NullPointerException when saving key (3317338)

###Plug-ins
* Reopening of FlexiProvider perspective fails (3189312)
* Grille: Umlaut errors in Ciphertext and Visualization boxes (3159275)
* FlexiProvider: Import of keys not working (2430656)
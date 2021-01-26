This page tracks improvement ideas and problems, questions the JCT team finds during testing sessions. It is maintained to lessen the burden on the issue tracker, using a more concise format. Many of these points need further explanation which is for now omitted for the sake of speed and conciseness. If you encounter one of these yourself and want to help fix it, please get in contact:

- You can reach us most of the time in our gitter channel: https://gitter.im/dschadow/jcryptool . This should be the quickest way to get help
- [mailto: simonjena@gmail.com](simonjena@gmail.com)
- Open one of these as their own issue in our trackers: https://github.com/jcryptool/crypto/issues https://github.com/jcryptool/core/issues — this is also encouraged.

As most of our current developers speak German, please forgive that sometimes whole sentences are in German. We plan to translate this page.

## Open questions

- Was passiert, wenn Nutzer den entpackten Ordner mit einem vorhandenen mergen? kann fehler geben oder JCT startet nicht...

## Found bugs and discussed improvement ideas


- [ ] Re-implement old "RSA" + "ElGamal" plugins. Former El-Gamal-Plugin feedback document: https://github.com/jcryptool/crypto/files/4368282/JCT-Feedback-before-Release_BE_v01_ElGamal.pdf
- [ ] Replace existing n-gram statistics implementations throughout JCT with the one in `org.jcryptool.crypto.classic.model`.
- [ ] Numbershark: Add a button in the toolbar that reads, checks and executes a series of moves (number choices) from a textfield. Example of a move sequence input: `516::[509,361,437,...,444]`.
- [ ] Multipartite Key Exchange: Provide ability to set parameters in main GUI (https://github.com/jcryptool/crypto/issues/230)
- [ ] Frequency analysis with n-grams: https://github.com/jcryptool/crypto/issues/264
- [ ] JCT command line console: Provide means to recall the last command, e.g. via arrow-up-key.
- [ ] classical algorithms provide an "generate key" button next to the resp. text field. see e.g.https://github.com/jcryptool/crypto/issues/247
- [ ] Analysis/Viterbi: switchable hex/char display/edit controls
    - There should be a toolbar button which centrally switches, for all fields and table rows in all tabs, the representation of characters, both plain- and ciphertext. In essence, it should be displayable against the alphabet of characters, and of bytes. That would give more power to the notion of "using XOR" mentioned throughout the UI.
- [ ] The keys of all encryption methods should be storable. *(this was issue crypto/#224, but it's scope ("encryption methods"?) was somewhat lacking in specificity)*
- [ ] Algorithm-Plugins should be able to process files
- [ ] implement about page with more info about JCT developers
- [ ] Operation view: after restart of JCT: only load existing operations on click of button in View
- [ ] nice2have html page source path anzeigen (kleiner footer)
- [ ] Toolbar-Buttons "letzte View" + andere Navigationshilfen? -- 0014
- [ ] Substitutionsanalyse: Alphabetzeichen zuerst listen
- [ ] MacVim-Problem -- in help handler besser öffnen?
    - MacVim Problem gefunden: - https://git.eclipse.org/c/platform/eclipse.platform.ui.git/tree/bundles/org.eclipse.ui.browser/src/org/eclipse/ui/internal/browser/SystemBrowserInstance.java#n36
- [ ] [Sign the Mac Release Build](https://github.com/jcryptool/core/issues/205)
- [ ] Script to export the online help TOC structure as plain text
- [ ] LOW/v1.1: A-Menu\DSA: soll auf Editorbasis laufen
- [ ] Konsistenz des workspace nach Sprachänderung
- [ ]  passende Schlüssel in Algorithmen-Perspektive sollten vorgefiltert werden
- [ ]  Favicon Onlinehilfe (Aber noch keine Idee wo zu fixen)
- [x]  Scrollen in Chinesischer Restsatz (@grthor: Wurde als wontfix eingeordnet. Die nicht scrollbaren Bereiche sind ScrolledComposites.)
- [x] Mac OS/X: Wenn (wie zB MacVim) eine app als Standard für HTML-Dateien eingetragen ist, so wird die Hilfe nicht im Browser geöffnet. (@grthor: Wurde als wontfix eingeordnet. Wenn Nutzer als Standardprogramm zum Öffnen von html-Dateien eine Texteditor setzen, müssen sie damit rechnen, dass html-Dateien nicht mehr korrekt angezeigt werden.)
- [ ] Fiat-Shamir: "Mehrmals ausführen"-Button bringt einen Dialog mit schlechtem (wrsl. nicht-Grid-) Layout hervor
- [ ] Alle Visualisierungsplugins vom Resize / 1. Startup untersuchen und fixen
- [ ] Tooltip in klassischen Verfahren (Wizard) bei "Alphabet anzeigen" kommt mehrfach
- [ ] example Hex editor does not open up again after restart (with or without -de {} change)
- [ ] Homomorphic RSA: Stabilität: Warum ist das Ergebnis negativ? Ich nehme an, weil 112.233.445 * 130.918.078 = 14.693.386.906.718.710  >  N= 536.870.912  ist. Sollte dann nicht besser eine Warnung kommen?
- [ ] CPU load for WOTS visual seems high. What is the background thread doing?
- [ ] Tooltip in klassischen Verfahren bei "Alphabet anzeigen" kommt mehrfach
- [ ] example Hex editor does not open up again after restart (with or without -de {} change)
- [ ] Vigenère breaker: Bilder -> Text
- [ ] Vigenère breaker: Textfields with white bg -> Labels (Thorben)
- [ ] Print Button rausnehmen
- [ ] in the online help in the browser, check if the JCrypTool instance has been closed and display a message that the tab may be closed
- [ ] HMacMD5: Passworteingabe falsch -> nicht direkt Abbruch des Wizards
- [ ] Kontextmenü im Hexeditor -> spiegeln der zutreffenden Optionen im "Edit"/"Bearbeiten"-Menü
- [ ] in the online help in the browser, check if the JCrypTool instance has been closed and display a message that the tab may be closed
- [ ] Zum schliessen: #313, Provide means to recall the last command, e.g. via arrow-up-key
- [ ] Mehr Details in "Neuen Schlüssel anlegen"-Display (e.g. HMacMD5)
- [ ] HMAC Key eingeben: `digest = hmac.new("key", "The quick brown fox jumps over the lazy dog").hexdigest()` --> JCT erlaubt es nicht, den Key auch als String (beliebige Länge) einzugeben!
- [ ] workspace-dependent menu language when switching languages (falsche menüsprache bei Language switch -> restart)(Prio: LOW; TODO)
- [ ] [Crypto-Issue: Command line console changes](https://github.com/jcryptool/crypto/issues/313)
- [ ] [Crypto-Issue: Visual plugin: Numbershark GUI changes and fixes](https://github.com/jcryptool/crypto/issues/237)  -- Mail anschauen
- [ ] Homomorphic RSA: Stabilität: Warum ist das Ergebnis negativ? Ich nehme an, weil 112.233.445 * 130.918.078 = 14.693.386.906.718.710  >  N= 536.870.912  ist. Sollte dann nicht besser eine Warnung kommen?
- [ ] *L5)* "Getting to know JCT / first steps" erleichtern
- [ ] Numbershark: Replay-Funktion einer Zahlenfolge
- [ ] Recherche: Onlinehilfe: Drucken einzelner Seiten (iframes) über Ctrl+P / Menü
- [ ] Multivariate Crypto / Rainbow: Wenn man Message ändert, sollte Signature gelöscht werden.
- [ ] example editor does not open up again after restart (with or without -de {} change)
- [ ] workspace-dependent menu language when switching languages
- [ ] HMacMD5: Passworteingabe falsch -> nicht direkt Abbruch des Wizards
- [ ] Background Job view (e.g. with Entropy Analysis) opens some times in the middle of the workbench. Reproduce (was it fixed with other perspective improvements?) and if necessary, fix
- [ ] Transposition analysis: (Linux) last transposition column is huge, rest is OK
- [ ] Vigenère breaker: funny text sizes, background is white vs. grey backdrop
- [ ] Vigenère Breaker: When opened at startup: [Log1]
- [ ] Vigenere Breaker: Bug: does not always work on the active editor, but the one that was active on view open
- [ ] Algorithmen-Dialoge: die letzten Einstellungen über eine Session hinweg merken
- [ ] Substitution analysis: no scrollbar
- [ ] Transposition analysis: huge bottom text area with filled table

## Textual improvement ideas

### Viterbi

In den beiden Dropdown-Controls unter "Plaintext 1" und "Plaintext 2"
sind die initial angezeigten Auswahl-Texte nicht enthalten (also die,
die die standardmäßig angezeigt werden).
Dadurch kann man nicht zu ihnen zurück, wenn man man einen anderen Text
gewählt hat!
Texte in den Dropdown-Menüs ebenfalls anbieten

### ARC4-Visual

- E: Bei den Balloon-Texten in "Misc settings" fehlt zweimal ein "h" bei
  "Determine, wether"  (muss "whether" heißen).
- D+E: In der GUI muss es in "Selection of the algorithm" / "Auswahl des
Algorithmus" statt "ARC" richtigerweise "ARC4" heißen.
- D+E: Viele Balloon-Texte haben "künstliche" Zeilenumbrüche. Sind da
aus Versehen harte Newlines im den Ressourcedateien drin?
- Vereinheitlichen: Alle Grupierungstitel wie englische Sätze
schreiben, bspw. "Calculated Values" --> "Calculated values".



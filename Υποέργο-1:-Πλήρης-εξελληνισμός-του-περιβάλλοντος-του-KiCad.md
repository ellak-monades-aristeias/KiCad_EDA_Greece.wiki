Αυτό το έργο έχει ως στόχο να μεταφραστεί πλήρως στα Ελληνικά το περιβάλλον του λογισμικού [Kicad](http://kicad-pcb.org/).

Αυτό γίνεται μεταφράζοντας τα κατάλληλα αρχεία .po, με βάση την τελευταία έκδοση του εκτελέσιμου κώδικα. 

Συγκεκριμένα, η μετάφραση στα Ελληνικά ξεκίνησε με το Ελληνικό αρχείο .po του [KiCad bazaar commit revno: 866](https://code.launchpad.net/~kicad-developers/kicad/doc) το οποίο ανανεώθηκε με το τα sources από το [KiCad GitHub commit 2e4136720dbe98facf8888f714fa4418228af49b](https://github.com/KiCad/kicad-source-mirror/commit/2e4136720dbe98facf8888f714fa4418228af49b).

Αφού μεταφράστηκε πλήρως, το Ελληνικό αρχείο .po ανανεώνεται τακτικά με νέες μεταφράσεις (από τα sources του KiCad) και με διορθώσεις. 

Για τη μετάφραση έχει χρησιμοποιηθεί το παρακάτω λεξικό όρων.

###Λεξικό Τεχνικών Όρων Ηλεκτρονικού Σχεδιασμού Πλακέτας (PCB)
| Ελληνικός όρος	|	Αγγλικός όρος	|
|-------------------|-------------------|
| 3Δ προβολή	|	3d viewer	|
| αγκύρωση	|	anchor	| ακροδέκτης	|	pin	|
| ακτίνα	|	spoke	|
| αλφαριθμητικό	|	string	|
| ανάλυση	|	parse	|
| αναφορά, ονομασία αναφοράς	|	reference	|
| αντεστραμμένο	|	inverted	|
| αντικολλητική μάσκα	|	solder resist mask	|
| αντίσταση συγκόλλησης	|	solder resist	|
| απόδοση	|	render	|
| απόκλιση	|	skew	|
| αποτύπωμα	|	footprint	|
| γομα	|	eraser	|
| γραμμή γραφικών	|	graphic line	|
| διάκενο	|	clearance	|
| διαμπερές	|	through (hole)	|
| διάτρηση	|	drill	|
| δίαυλος	|	bus	|
| δίκτυα μίας έδρας	|	single pad nets	|
| δρομολόγηση	|	route	|
| δρόμος	|	pcb trace / track	|
| έδρα	|	antipad	|
| έδρα	|	pad	|
| ΕΗΚ, Έλεγχος Ηλεκτρικών Κανόνων	|	ERC, Electronics Rules Check	|
| ΕΚΣ, Έλεγχος Κανόνων Σχεδίασης	|	DRC, Design Rules Check	|
| εξάρτημα	|	component	|
| έξοδος	|	output	|
| επάνω πλευρά	|	top side	|
| επεξεργαστής σχεδίασης σελίδας	|	page layout editor	|
| επιλογή	|	option / choice / selection	|
| επίπεδο	|	layer	|
| επίπεδο eco	|	eco layer	|
| επίπεδο σχεδίων	|	drawings layer	|
| επίπεδο επικόλλησης	|	adhesive layers	|
| επισήμανση	|	flag	|
| ζώνη	|	zone	|
| θαμμένο via	|	buried via	|
| θύρα	|	port	|
| θύρα ισχύος	|	power port	|
| κατάλογος βιβλιοθήκης | library table |
| κατοπτρισμός, καθρέφτισμα	|	mirror	|
| κάτω πλευρά	|	bottom side	|
| κενό	|	gap	|
| κοίλες γωνίες	|	fillet	|
| κώδικας g	|	g code	|
| λειτουργία γεμίσματος	|	filled mode	|
| λειτουργία περιγράμματος	|	sketch mode	|
| λειτουργία περιγράμματος	|	outline mode	|
| λίστα δικτύων	|	netlist	|
| λίστα υλικών	|	bill of materials	|
| λοξότμηση	|	chamfer	|
| μάσκα συγκόλλησης	|	solder mask	|
| μέρος	|	unit	|
| μεταξοτυπία	|	silk screen	|
| μετατόπιση | σπρώξιμο	|	push | shove	|
| μετατόπιση,θέση	|	offset	|
| ανύψωση και τοποθέτηση	|	pick and place |
| μικρο-ρύθμιση, ρύθμιση	|	tune	|
| μπροστινή όψη	|	front view	|
| ονοματοδοσία	|	annotate	|
| όρια πλακέτας	|	board edge	|
| παλαιότερου τύπου	|	legacy	|
| παραπομπή πλαισίου	|	frame reference	|
| πάστα συγκόλλησης	|	solder paste	|
| περίγραμμα πλακέτας	|	board outline	|
| πίνακας	|	matrix	|
| πίσω όψη	|	back view	|
| πλαίσιο	|	box (για ui)	|
| πλοηγός	|	navigator	|
| πρόγραμμα προβολής pdf	|	pdf viewer	|
| προκαθορισμένο	|	default	|
| πρόσθετο	|	plugin	|
| προτιμώμενο	|	favourite	|
| ρύθμιση	|	setting / configuration	|
| σημάδι	|	marker	|
| σκιαγράφηση	|	hatch	|
| στέλεχος	|	stub	|
| στοίβα έδρας	|	padstack	|
| σύγκρουση, ασυμβατότητα	|	conflict	|
| συντόμευση	|	hotkey	|
| συνώνυμο	|	alias	|
| σύρμα	|	wire	|
| σύρσιμο	|	drag	|
| συστοιχία	|	array	|
| σχεδίαση	|	design	|
| σχέδιο	|	drawing	|
| σχεδιογραφώ	|	plot	|
| σχηματικό διάγραμμα, σχηματικό	|	schematic	|
| τόξο	|	arc	|
| τρύπα	|	hole	|
| φάκελος	|	folder / directory	|
| φύλλο δεδομένων	|	data sheet	|
| φωλιά συνδέσεων	|	ratsnest	|
| χαλκός	|	copper pour	|
| χώρος αποτυπώματος	|	courtyard	|
| χώρος σχεδίασης	|	canvas	|
| ψευδώνυμο	|	nickname	|
| excellon	|	excellon	|
| gerber	|	gerber	|
| NPTH	|	NPTH, Non Plated Through Hole	|
| PTH	|	PTH, Plated Through Hole  |
| SMD	|	SMD, Surface Mounted Device	|
| Via	|	Via	|

Πηγές μετάφρασης:
* http://iate.europa.eu/
* https://translate.google.com/
* http://www.gnome.gr/glossary/
* http://www.moto-teleterm.gr/en/search_en.asp
* http://www.linguee.com/english-greek/search
* "Σύντομος οδηγός χρήσης του σχεδιαστικού προγράμματος Orcad - ΤΕΙ Πειραιά Τμήμα Ηλεκτρονικής", http://auto.teipir.gr/sites/default/files/orcad_2.pdf
* "Πλακέτες τυπωμένων κυκλωμάτων - ΤΕΙ Πειραιά Τμήμα Ηλεκτρονικής", http://www.electronics.teipir.gr/personalpages/papageorgas/download/2/shmeiwseis/pcb_fuse_translation_3.pdf
* "EAGLE: Βιβλίο καθηγητή", http://reader.ekt.gr/bookReader/show/index.php?lib=EDULLL&item=1433&bitstream=1433_01#page/1/mode/2up
* "Dictionary of Standard Modern Greek", http://www.greek-language.gr/greekLang/modern_greek/tools/lexica/triantafyllides/
* "Εργαστηριακές σημειώσεις - ΤΕI Λαμίας - Σχολή τεχνολογικών εφαρμογών τμήμα ηλεκτρονικής", www.eln.teilam.gr/sites/default/files/%20CAD.DOC
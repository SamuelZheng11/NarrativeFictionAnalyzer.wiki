Welcome to the NarrativeFictionAnalyzer wiki!
The classes are documented below

Overview:
Project is built on top of CoreNLP an NLP library, we do not own CoreNLP, it can be found here: https://stanfordnlp.github.io/CoreNLP/

Loading Models: 
	Loading a model works by reading in a file from the "savedModels" folder. the exact name must be specified

Loading TXT and ePubs:
	A TXT and ePub must be placed in the coresponding file, the file name and file extention must be specified for TXTs. 
	only file names are needed for epubs.

Analysing your own texts: 
	You may enter any 

CoreNLP Model Loading times: 
	Loading the model on the first run of texts may take up to 30 seconds (as CoreNLP spins up an instance of a neural net model).
	after the initial load, models do not need to be loaded again
	the CoreNLP model will load (automatically) each time the application/GUI is run

Code:
	analyser/launcher/Launcher: This class performs all the nessasary steps to getting texts and infrastrcutrue setup so 
					that the input texts can be analysed.

	analyser/narrative_model/bookLocation: Class representing information about where a sentence/word is in the analysed text
	analyser/narrative_model/Entity: Class representing a perons/name/organisation (and sometimes location) in the analysed text 
	analyser/narrative_model/Location: Class representing a location in the analysed text
	analyser/narrative_model/Model: Class/Object that holds all of the ModelObjects in an analysed text
	analyser/narrative_model/ModelObject: Interface that all represented things in the analysed text must implement (eg Entity, Location, Relationships, etc.)
	analyser/narrative_model/Modifer: Represents a description of an entity, location, relationship, etc
	analyser/narrative_model/Relationship: Represents a modifer/description between two entities (has a word and two entities in object instance)
	analyser/narrative_model/Scene: Represents a setting/scene in the analysed text

	analyser/narrative_model/Analyser: Object that does the entity detection and relationship extraction of a given text
	analyser/narrative_model/Context: Holds information about past sentence to inference pronouns

	async/AsyncRunningException: Throws a RuntimeExpection representing something unexpected has happened when running the analyser
					from the Graphical User Interface
	async/NarrativeFictionAsyncCaller: Interface which all GUI's/callers to the analyser's Launcher must implement, it includes
						functions that the analyser uses to inform callers about the analysed models.
	async/NarrativeFictionAsyncWorker: Class that invokes the analyser to perform analysation of given texts

	ui/*.fxml: file that defines the way a respective screen should look
	ui/UI[*]Controller: defines what should be done on the respective screen when a button is clicked 
	ui/words.jpg: background image, retrieved from "https://www.google.com/search?hl=en-NZ&sxsrf=ACYBGNT6Tl19JgH462TGkyPHkps2sNLa4w:1571461498174&q=visual+arts&tbm=isch&tbs=simg:CAQSkwEJ4lLaFPAfWjcahwELEKjU2AQaAAwLELCMpwgaYgpgCAMSKOoJvAPpCd4I7QmPCt8I3wnSAqQTsTWZNbko0yf5Pbk1mjWyNe4igzcaMDMeryL7CjaVprUmMFNys1jQY_1knnUubo-8U5l_1FRkwg95rJHpyFRyX5Wd06suNqECAEDAsQjq7-CBoKCggIARIEqUv2Igw&sa=X&ved=0ahUKEwjYvoGjxqflAhVOT30KHT0IA6oQwg4ILigA&biw=1536&bih=722#imgrc=owYF5GwkRMuPDM"
	ui/SceneCommons: static class defining methods that all controllers can call, eg return to main menu function
	ui/SceneLoader: assists with switching between screens eg main menu screen -> load models screen
	ui/UIConstants: Used to define file extentions and other constant strings/numbers used by all controllers
	ui/UILauncher: Sets up the application's UI for view/launch
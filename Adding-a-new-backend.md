# Adding a new backend #

To add a new type of Cloud Service into the backend , have a look at the ```backend/documentHandler/abstractDocumentHandler``` Class.
You can implement a serialization of this Class into a unique file e.g. ```myHandler.php``` and follow the internal structure of function calls of the ```backend/requestHandler.php``` to automatically merge the results with any other documentHandler you want to use. This merging process is done by the ```documentHandlerMain``` Class.

# _construct #

The constructor of your Class is initialized with the config Token given by the ```documentHandlerMain``` Class which itself takes it from ```backend/serviceConfigs``` where you can add a configuration file e.g. ```myHandlerConfig.ini```. The config Token itself is a standard associative php array for every line in the ini you defined.

# other functions #

Every other function of the ```abstractDocumentHandler``` class revolves around the usage of id strings for an easier interchangeable format for the whole backend.
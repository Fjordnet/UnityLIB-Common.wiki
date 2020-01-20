# DataCache

The DataCache is a service that provides a single point of storage and access for in-memory data storage. Data is stored in typed containers and accessed via generic Insert and Get methods. [Originally developed for loading local files, caching server responses]

## Key Components
### DataEntry

DataEntry is the base class for DataCache entries. To begin using the DataCache, you must derive a new type from DataEntry and override the Id property. DataEntries can be populated with unique fields or encapsulate existing types used throughout your application.

### DataCacheEntry

DataCacheEntry is an extended System.Collections.Generic.Dictionary<string, DataEntry> with additional functionality. [This is a behind-the-scenes class and your'e not expected to to touch this.]

### DataCache

[Add this as a field of another class and call Insert, then Get. Can wrap a singleton or a service around it or whatever. Have fun.]
# DataCache

The DataCache is a service that provides a single point of storage and access for in-memory data storage. [Works best with loading local files, caching server responses]

## Key Components

### DataEntry

DataEntry is the base class for data entries. All data types intended to be used with the DataCache must derive from this class. New types must override the Id property to provide a unique value for each unique piece of data.

### DataCacheEntry

### DataCache


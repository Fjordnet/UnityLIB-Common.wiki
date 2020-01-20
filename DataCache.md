# DataCache

The DataCache is a service that provides a single point of storage and access for in-memory data storage. Data is stored in typed containers and accessed via generic Insert and Get methods. [Originally developed for loading local files, caching server responses]

## Key Components
### DataEntry

DataEntry is the base class for DataCache entries. Everything stored in the DataCache MUST inherit from DataEntry.

Derived types must override the Id property to return a unique value for each datum. [not each type; i.e. Account could have an ID it returns.]. 

Example DataEntry:
```
class Account
{
	public string id;
	public string displayName;
	public Texture2D avatar;
}

class AccountData : DataEntry
{
	public override string Id { return _account.id; }
	private Account _account;
}
```
### DataCacheEntry

DataCacheEntry is an extended System.Collections.Generic.Dictionary<string, DataEntry> with additional functionality. [This is a behind-the-scenes class and your'e not expected to to touch this.]

### DataCache

[Add this as a field of another class and call Insert, then Get. Can wrap a singleton or a service around it or whatever. Have fun.]
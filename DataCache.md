# DataCache

The DataCache is a service that provides a single point of storage and access for in-memory data. Data is stored in typed containers and accessed via generic Insert and Get methods. Ideal uses include caching the contents of local files or server responses.

## Key Components
### DataEntry

DataEntry is the base class for DataCache entries. Everything stored in the DataCache MUST inherit from DataEntry and derived types must override the Id property to return a unique value for each datum. 

Example DataEntry:
```
class Account
{
	public string id;
	public string displayName;
	public Texture2D avatar;
	public Account(string _id, string _displayName, Texture2D _avatar) { ... }
}

class AccountData : DataEntry
{
	public override string Id { return _account.id; }
	private Account _account;
	public void Populate(Account act) { _account = act; }
}
```
### DataCacheEntry

DataCacheEntry is an extended System.Collections.Generic.Dictionary<string, DataEntry> with additional methods for inserting and accessing data. This class is not intended to be used directly. 

### DataCache

DataCache contains a collection of DataCacheEntries and provides top level functions for inserting and accessing data. The most commonly used methods are InsertData<T> and GetData<T>. 

Example usage:

```
DataCache dataCache = new DataCache();
Account account = new Account("", null);
AccountData accountData = new AccountData("123", "Bob", null);
accountData.Populate(account);
dataCache.InsertData<AccountData>(accountData);

...

AccountData accountData = dataCache.GetData<T>("123");

```

[Add this as a field of another class and call Insert, then Get. Can wrap a singleton or a service around it or whatever. Have fun.]
# PersistentServices

PersistentServices provides a single common point of access for all services throughout a project. This mitigates the need for separate singletons for each individual service.

# Setup

* Create a prefab and attach a PersistentServices script to it.
* Create objects for each service you intended to be persistent.
* Add each child object to the PersistentServices prefab.

# Usage

* Call the static method `PersistentServices.GetService<T>()` to retrieve the desired service.

# Example

```
class DataCacheService
{
	public DataCache dataCache;
}

...

DataCacheService dataCacheService = PersistentServices.GetService<DataCacheService>();
AccountData accountData = dataCacheService.dataCache.GetData<AccountData>("123");

```

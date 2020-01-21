# SingletonBehaviour

SingletonBehaviour is a MonoBehaviour with global accessibility through the Instance parameter. Singletons are typically used when a class or service is a dependency of multiple other classes and/or systems.

# Caveat!

**Think carefully before making your class extend SingletonBehaviour.** If your project already includes multiple singletons, consider using [[PersistentServices]] instead.
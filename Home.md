Welcome to the android-client wiki!

###Database remarks

The database system needs a Context to load from files. Context at the moment is set to NetworkService or RegistryService or TeambuilderActivity whenever they're created, maybe it should be more flexible. (Having a context set prevents said context to be completely deleted from memory)
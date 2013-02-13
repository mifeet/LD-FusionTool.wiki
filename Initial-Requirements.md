The purpose of CR-batch is to apply Conflict Resolution (CR), as implemented in [ODCleanStore] (https://sourceforge.net/p/odcleanstore/wiki/Home/), to entire datasets (opposed to usage in ODCleanStore for small query results). CR-batch will be a standalone executable which 
* gets credentials for an ODCleanStore clean database instance, specification of which data to process and other CR settings and
* produces files with processed data, i.e. having URI resources resolved according to owl:sameAs links in the data and having conflicting values resolved according to CR settings (see [ODCleanStore documentation](http://sourceforge.net/projects/odcleanstore/files/manual/)).


***

# Assumptions
* CR-batch should be run on a clean database instance of ODCleanStore. It expects triples organized to named graphs with associated metadata and other attached named graphs as added by ODCleanStore.
* owl:sameAs links may be created by Linker transformer. owl:sameAs links pointing between data from two named graphs are stored in an attached graph for one of the two linked named graphs.
* For the first version, we may assume, that relevant owl:sameAs links and named graph metadata fit in the memory
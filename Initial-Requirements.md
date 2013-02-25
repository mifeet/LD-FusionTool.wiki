The purpose of CR-batch is to apply Conflict Resolution (CR), as implemented in [ODCleanStore] (https://sourceforge.net/p/odcleanstore/wiki/Home/), to entire datasets (opposed to usage in ODCleanStore for small query results). CR-batch will be a standalone executable which 
* gets credentials for an ODCleanStore clean database instance, specification of which data to process and other CR settings and
* produces files with processed data, i.e. having URI resources resolved according to owl:sameAs links in the data and having conflicting values resolved according to CR settings (see [ODCleanStore documentation](http://sourceforge.net/projects/odcleanstore/files/manual/)).


***
# Assumptions
* CR-batch should be run on a clean database instance of ODCleanStore. It expects triples organized to named graphs with associated metadata and other attached named graphs as added by ODCleanStore.
* owl:sameAs links may be created by Linker transformer. owl:sameAs links pointing between data from two named graphs are stored in an attached graph for one of the two linked named graphs.
* For the first version, we may assume, that relevant owl:sameAs links and named graph metadata fit in the memory


# Requirements
* Constraints on which named graphs are to be processed can be given. The named graphs can be limited to the latest version (odcs:isLatestUpdate) and given publishers, for example.
* Conflict resolution applied to data will
    * replace all occurring URIs connected with an owl:sameAs path with a single chosen URI ("canonical URI")
    * resolve conflicting values occurring as objects of triples having the same subject and predicate (after URIs are replaced with canonical URIs) according to given CR settings (e.g. choose latest value, choose best value, compute average)
* There will be an option to export resolved canonical URIs and import them as preferred canonical URIs in another run of CR-batch.
* The user can choose whether conflicts and owl:sameAs links are resolved for all data to be processed in one go, or separately for named graphs having a different publisher. In the latter case, the output will also contain owl:sameAs links connecting data from different publishers.
* Optionally, a constraint can be given (as a SPARQL pattern) on which triples the user is interested in. The output will then contain only these initial triples and triples transitively reachable from the initial triples _after_ CR is applied.
* The output consists of resolved triples in TTL together with metadata and additional provenance metadata. If conflicts are resolved separately per publisher, there will be a separate output file for each publisher and a file containing owl:sameAs links connecting data from different publishers.
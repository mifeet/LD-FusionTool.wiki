*Resolution strategy* defines how to resolve data conflicts that when integrating data from multiple sources. The strategy can be defined in `<ResolutionStrategy>` and `<DefaultStrategy>` tags in a LD-FusionTool configuration file (see [examples](https://github.com/mifeet/LD-FusionTool/tree/master/examples)).

Resolution strategy is defined by three configurable options: _conflict resolution function_, expected _value cardinality_, and _aggregation error strategy_.

## Conflict Resolution Functions
TODO

## Expected Value Cardinality
Expected value cardinality affects how quality is computed for resolved [quads](https://en.wikipedia.org/wiki/Named_graph#Named_graphs_and_quads) produced by LD-FusionTool. 

Possible values:
* `MANYVALUED` - it is valid for the respective property to have multiple values (e.g., authors of a paper)
* `SINGLEVALUED` - the respective property should have a single value (e.g., a birth date); quality value will be decreased if multiple values are present (depending on their similarity/difference)

## Aggregation Error Strategy

Aggregation error strategy determines how values that cannot be processed by the given conflict resolution function should be treated. E.g., string values cannot be averaged using the `AVG` resolution function. Such values can be either discarded, or included in the result.

Possible values:
* `IGNORE` - discard values that are not accepted by resolution function
* `RETURN_ALL` - include all values that are not accepted by resolution function in the result
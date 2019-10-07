### Result Deduplication



#### Basic Equivalence

##### Literal Equivalence

The exact same record (same GID).

##### Layer equivalence

Records share the same layer.



#### Property Equivalence

##### Literal Equivalence

Identical properties.

##### Fuzzy Equivalence

Lexographically equivalent properties after applying a normalization algorithm (within a threshold).

##### Superset/Subset Equivalence

One record has a property set which is unset on the other record.



#### Hierarchical Equivalence

##### Literal Equivalence

Identical parentage (all levels above the level of the record are exactly the same).

##### Superset/Subset Equivalence

One record has a parent level set which is unset on the other record.



#### Conceptual Equivalence

##### Synonym Equivalence

Two concepts which are pure synonyms as 'Holland' & 'The Netherland' (or translations of the same name).

##### User Experience Deduplication

Domain rules to enhance the user experience, such as only showing one version of a [state,city] or [country,city] combinations where multiple options are undesirable.

> Note: this differs from other cases as it requires inter-layer equivalence checks
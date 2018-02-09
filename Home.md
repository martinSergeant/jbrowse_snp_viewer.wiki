# Developer Documentation
## The VCF file
In the header, you can add metadata associated with the strains. This needs to be in the format of a dictionary with the identifiers in the tree pointing to a dictionary of key value pairs describing the strain
e.g.

`##metadata={"S127":{"name":"bug1","country":"brazil"},"S128":{"name":"bug2","country":"Germany"}}`

Also  deletions are specified in as ALT , but each strain can have different length , therefore need to add a 

`##ALT=<ID=DEL,Description="Deletion">`


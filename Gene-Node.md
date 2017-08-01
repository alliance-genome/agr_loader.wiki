# Gene
## Description
TODO
## Additional Labels
TODO
## Fields
* primaryKey (required): [primaryId from BGI](https://github.com/alliance-genome/agr_schemas/blob/66f5dde1174b28b7ac61cb38fd2926c95c9171e0/basicGeneInformation.json#L10-L13).
* symbol
* taxonId
* name
* description
* geneSynopsisUrl
* species
* geneLiteratureUrl
* category
## Incoming Relationships (_originating node class_)
## Outgoing Relationships (_target node class_)
* ASSOC (_Association_)
* ALSO_KNOWN_AS ([_SecondaryIds_](https://github.com/alliance-genome/agr_loader/wiki/SecondaryIds-Node))
* ALSO_KNOWN_AS ([_Synonyms_](https://github.com/alliance-genome/agr_loader/wiki/Synonyms-Node))
* ALSO_KNOWN_AS ([_ExternalIds_](https://github.com/alliance-genome/agr_loader/wiki/ExternalIds-Node))
* ANNOT_TO (_SOTerm_)
* ANNOT_TO (_GOTerm_)
## Bidirectional Relationships (_orig/target node class_)
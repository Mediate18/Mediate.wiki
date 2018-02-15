* A Person object describes a person that lived in the 18th century.
* An Item object describes an item that belonged to a collection.
* Between a Person object and an Item object there may be one or more relations with the following roles:
  - Owner
    - The relation has a start date (year) to denote when a person became owner of an item
    - Relations between multiple Person objects and a single Item object, and each relation has a different start date, denotes that the item changes owners.
  - Author
* A Catalogue object describes from a 18th century catalogue of items (books, ...).
* Between a Person object and a Catalogue object there may be a relation with the following role:
  - Owner
    - The relation has a start date (year) to denote when a person became owner of an catalogue.
    - Relations between multiple Person objects and a single Catalogue object, and each relation has a different start date, denotes that the catalogue (and the items that refer to the catalogue) changes owners.
    - Relations between multiple Person objects and a single Catalogue object, and each relation has the same start date, denotes that the catalogue (and the items that refer to the catalogue) has multiple owners at a time.
* A CatalogueEntry object describes an entry in the list of the referred Catalogue object.
  - Each CatalogueEntry object refers to one catalogue object.
* An CatalogueItem object describes a part of a CatalogueEntry object.
  - Each CatalogueItem object refers to one Catalogue object.
  - Each CatalogueItem object refers to one Item object.
* A *collection* is a implicit aggregation of catalogues (their entries and these entries' items) and items not in a catalogue that refer to a single Owner (which is a Person object). 
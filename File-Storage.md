To confront the limitations of file IO, CamaDB uses a combination of:

* Dedicated BTree index files to ensure fast lookup
* Many record files to ensure fast lookup

**As opposed to**

* loading large quantities into memory and traversing
* streaming files 
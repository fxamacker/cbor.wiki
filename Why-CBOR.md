## Why CBOR?

Some projects using [fxamacker/cbor](https://github.com/fxamacker/cbor) replaced protobuf, encoding/json, or encoding/gob.  For example, by replacing gRPC+protobuf with gRPC+CBOR.

Reasons for using [CBOR](https://en.wikipedia.org/wiki/CBOR) include: 

- CBOR is an IETF Internet Standard designed to be relevant for decades without breaking changes.  

- CBOR is designed to offer extensibility without the need for version negotiation. 

- Data is self-describing and avoids problems caused by generated code (or schemas) being out of sync with data.  

- Data is smaller and more efficient to process than JSON.  And CBOR's generic data model is a superset of JSON's.  

- Using CBOR can reduce time spent maintaining large systems, especially when used with Go struct tags like `toarray` and `keyasint` provided by fxamacker/cbor.
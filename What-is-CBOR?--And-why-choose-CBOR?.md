# What is CBOR?

[CBOR](https://tools.ietf.org/html/rfc8949) is a concise binary data format inspired by [JSON](https://www.json.org) and [MessagePack](https://msgpack.org).  CBOR is defined in [RFC 8949](https://tools.ietf.org/html/rfc8949) (December 2020) which obsoletes [RFC 7049](https://tools.ietf.org/html/rfc7049) (October 2013).  

CBOR is an [Internet Standard](https://en.wikipedia.org/wiki/Internet_Standard) by [IETF](https://www.ietf.org).  It's used in other standards like [WebAuthn](https://en.wikipedia.org/wiki/WebAuthn) by [W3C](https://www.w3.org), [COSE (RFC 8152)](https://tools.ietf.org/html/rfc8152), [CWT (RFC 8392)](https://tools.ietf.org/html/rfc8392), [CDDL (RFC 8610)](https://datatracker.ietf.org/doc/html/rfc8610) and [more](CBOR_GOLANG.md).

## Why CBOR?

It depends on your requirements and priorities. Reasons for using CBOR include: 

- CBOR is an IETF Internet Standard designed to be relevant for decades without breaking changes.  

- CBOR is designed to offer extensibility without the need for version negotiation. 

- Data is self-describing and avoids problems caused by generated code (or schemas) being out of sync with data.  

- Data is smaller and more efficient to process than JSON.  And CBOR's generic data model is a superset of JSON's.  

- Using CBOR can reduce time spent maintaining large systems, especially when used with Go struct tags like `toarray` and `keyasint` provided by [fxamacker/cbor](https://github.com/fxamacker/cbor#cbor-codec-in-go).

Given these reasons, some projects replaced JSON with CBOR.  Or migrated from gRPC+protobuf to gRPC+CBOR.
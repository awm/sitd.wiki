A New Document Request (NDR) contains the information necessary to add a new document record to the database, along with its first revision record.  If the document has an electronic form it may also be included in the request so that it can be added to the document file store.

The request data is formatted as JSON, and the document body, if any, is appended to the JSON document.

```jsonc
{
    "type": "NDR",
    "properties": {
        "name": "Sample Document",
        "uuid": "4be1577b-ff82-4bd1-9a38-ab99ff7eb7d8",
        "expiry": "2031-03-17T19:28:53Z",
        "description": "A sample document",
        "signature": "Tm90IGEgcmVhbCBzaWduYXR1cmUuLi4=",
        "tags": [
            "project:sitd",
            "example"
        ],
        "nrr": {
            "time": "2021-03-17T19:28:53Z",
            "creator": "399b0101-c6bf-4093-8afd-d08fa59d413b",
            "client": "3c22fc10-39ad-499c-bd2e-2e0a1c2885b9",
            "filetype": "application/pdf",
            "filename": "example.pdf",
            "location": null,
            "attached": true,
            "size": 191973,
            "key": "VGhpcyBpcyBub3QgYSByZWFsIGtleS4=",
            "signature": "QW5vdGhlciBmYWtlIHNpZ25hdHVyZQ==",
            "tags": [
                "draft"
            ]
        }
    }
}
/* Encrypted document body follows as binary. */
```

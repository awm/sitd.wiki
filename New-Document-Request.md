A New Document Request (NDR) contains the information necessary to add a new document record to the database, along with its first revision record.  If the document has an electronic form it may also be included in the request so that it can be added to the document file store.

The request data is formatted as JSON, and the document body, if any, is appended to the JSON document.  If a document is appended, then a NUL character is placed between the JSON and the start of the document body to help prevent poorly behaved JSON parsers from running into the document body.  The start of the document body can be obtained by subtracting the `.nrr.size` value from the full size of the NDR.

```jsonc
{
    "type": "ndr",
    "properties": {
        "name": "Sample Document",
        "uuid": "4be1577b-ff82-4bd1-9a38-ab99ff7eb7d8",
        "expiry": "2031-03-17T19:28:53Z",
        "description": "A sample document",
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
            "compressed": false,
            "size": 191973,
            "key": "VGhpcyBpcyBub3QgYSByZWFsIGtleS4=",
            "signature": "Tm90IGEgcmVhbCBzaWduYXR1cmUuLi4=",
            "tags": [
                "draft"
            ]
        }
    }
}
/* A NUL byte and then the binary encrypted document body follow. */
```

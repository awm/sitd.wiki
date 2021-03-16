_An outline of the life cycle of a document and its revisions._

1. A client determines that a new document is to be added.  This could be through an automated monitoring process, API call, or direct user request.
2. The client creates a New Document Request (NDR) and populates it with the appropriate document metadata.  If the document is available in electronic form, it is encrypted and appended to the NDR.
3. When the client next connects to the server, it uploads the NDR.
    1. The server creates a new document record.
    2. The server creates a new revision record.
    3. If a document body was appended to the NDR, it is split off and stored in the document repository.
4. Later, a client determines that a new revision of the existing document is to be added.
5. The client creates a New Revision Request (NRR) and populates it with the appropriate document metadata.  If the document is available in electronic form, it is encrypted and appended to the NRR.
6. When the client next connects to the server, it uploads the NRR.
    1. The server creates a new revision record.
    2. If a document body was appended to the NRR, it is split off and stored in the document repository.
7. Later, a client requests a revision of the document.
    1. The server retrieves the document and revision information from the database.
    2. The server retrieves the document body from the document store, if applicable.
    3. The server returns the resulting data to the client as a Requested Document Response (RDR).
8. Later, a client requests that the document be deleted, or the document expires.  The deletion is only allowed to proceed if the configured rules allow it.
    1. The server deletes the stored document revisions from the document repository.
    2. The server deletes the document and revision records from the database.

![Document Lifecycle](https://github.com/awm/sitd/blob/main/documentation/diagrams/document-life-cycle.drawio.svg)
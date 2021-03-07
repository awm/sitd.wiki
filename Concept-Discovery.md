This page outlines general concepts and use cases for the "System for the Integrity and Traceability of Documents" (SITD), pronounced as "sighted" or "cited."

# Goals

SITD is intended to help with the following common professional responsibilities:
* Maintaining regulatory compliance.
* Meeting documentation retention requirements.
* Documented checking and reviewing.
* Maintaining workflows for authentication of documents.
* Providing organized and searchable historical project data.

# Concepts

![High-level Structure](https://github.com/awm/sitd/blob/main/documentation/diagrams/high-level-structure.drawio.svg)

* Clients provide one or more input sources.
* Input sources are the mechanism by which documents enter the system.
* Examples of input sources:
  * Phone camera
  * File system directory
  * Cloud storage location
  * Scanner
  * Email application
* When a client detects a new document from an input source:
  * Rules are evaluated to determine if the document should be collected and if additional actions should be applied.
  * Collected documents have an associated metadata record generated.
  * Actions for collected documents include:
   * Assigning tags or labels to the document in its metadata.
   * Compressing the document for storage.
   * Encrypting the document for storage.
   * Requesting confirmation from the user to collect the document.
   * Requesting a signature of seal from the user.
   * Recording the relationship to previous versions of the document.
* Once a document has passed all local checks, it is sent to the server along with the generated metadata.
* Server records metadata in the database and stores document in the document store.
* Documents may be entered with only metadata (no document body) to record the location and status of physical documents.
* Rule templates may be created for different professions or areas of practice.
* Clients may cache entries locally if the server is not immediately available.
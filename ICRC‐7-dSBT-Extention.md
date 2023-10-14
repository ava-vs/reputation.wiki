|ICRC|Title|Author|Discussions|Status|Type|Category|Created|
|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
|7ext|Dynamic Soulbound Token Extention|Ilia Agafonov (@ilialor)|--|Draft|Extention|ICRC-7|2023-10-14|

# !!!!Draft!!! ICRC-7 Extention

### ICRC-7 Dynamic Soulbound Token Extention (ICRC7-dSBT)

#### 1. Overview:

ICRC7-dSBT is an extension of the ICRC-7 standard. This extension implements the "soul binding" feature, which allows tokens to be bound to the user when they are minted and prevent their subsequent transfer.

#### 2. Data:

- **Account**: An account that can have multiple sub-accounts. Each sub-account is identified by a 32-byte string.

#### 3. Token Management Methods:

- **icrc7_collectionUri**: Returns the URI containing collection information.
- **icrc7_badgeUri**: Returns the URI containing specific token instance information.
- **icrc7_metadataFormat**: Returns the metadata format of the token.
- **icrc7_locked**: Checks if a token is locked, preventing it from being transferred.
- **icrc7_lock**: Locks a token, making it non-transferable.
- **icrc7_unlock**: Unlocks a token, allowing it to be transferred.

#### 4. Collection Management Methods:

- **icrc7_createCollection**: Creates a new ICRC-7 collection. Takes collection metadata (e.g., name, symbol, image, etc.) and returns the identifier of the new collection.
- **icrc7_updateCollection**: Modifies the metadata of an existing collection. Takes the collection identifier and new metadata. Can only be invoked by the collection owner.
- **icrc7_deleteCollection**: Deletes a collection and all its associated tokens. Takes the collection identifier. Can only be invoked by the collection owner.

#### 5. Events (for future implementation of event system):

- **Mint**: Triggered when a new token is minted. Contains `badgeId`, `nftAddress`, and `nftTokenId`.
- **CollectionCreated**: Triggered upon the creation of a new collection. Contains the collection identifier and metadata.
- **CollectionUpdated**: Triggered upon updating a collection's metadata. Contains the collection identifier and the new metadata.
- **CollectionDeleted**: Triggered upon the deletion of a collection. Contains the identifier of the deleted collection.

---

The ICRC7-dSBT extension provides a some functions for creating non-transferable tokens on the Internet Computer, considering the features and requirements of ICRC-7.
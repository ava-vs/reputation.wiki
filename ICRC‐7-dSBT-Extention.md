|ICRC|Title|Author|Discussions|Status|Type|Category|Created|
|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
|XXext|Dynamic Soulbound Token Extention|Ilia Agafonov (@ilialor)|--|Draft|Extention|ICRC-7|2023-10-14|

# !!!!Draft!!! ICRC-7 Extention

## ICRC-7 Dynamic Soulbound Token Extention (ICRC7-dSBT)

### 1. Overview:

ICRC7-dSBT is an extension of the ICRC-7 standard. This extension implements the "soul binding" feature, which allows tokens to be bound to the user when they are minted and prevent their subsequent transfer.

### 2. Data:

- **Account**: An account that can have multiple sub-accounts. Each sub-account is identified by a 32-byte string.

### 3. Token Management Methods:

#### Method to retrieve the URI containing collection information

```candid "Methods" +=
icrcxx_collectionUri : (collectionId: nat) -> variant { Ok: text; Err: Error; };
```

#### Method to retrieve the URI containing specific token instance information

```candid "Methods" +=
icrcxx_badgeUri : (tokenId: nat) -> variant { Ok: text; Err: Error; };
```

#### Method to retrieve the metadata format of the token

```candid "Methods" +=
icrcxx_metadata_format : (tokenId: nat) -> variant { 
  Ok: text;   // custom format type such as "ava", "agorapp", "dfinity", etc.
  Err: Error; 
};
```

#### Method to check if a token is locked, preventing it from being transferred

```candid "Methods" +=
icrcxx_locked : (tokenId: nat) -> (bool) query;
```

#### Method to lock a token, making it non-transferable

```candid "Methods" +=
icrcxx_lock : (tokenId: nat) -> variant { 
 Ok: nat;     // tokenId
 Err: Error; 
};  
```

#### Method to unlock a token, allowing it to be transferred

```candid "Methods" +=
icrcxx_unlock : (tokenId: nat) -> variant { 
 Ok: nat;    // tokenId
 Err: Error; };
```

### 4. Collection Management Methods:

####  Creates a new ICRC-7 collection.

```candid "Methods" +=
icrcxx_createCollection : (record {
  metadata: record {
    collectionName: text;
    symbol: text;
    image: opt blob;
    description: opt text;
  };
}) -> variant { 
 Ok: nat;        // collectionId
 Err: Error; };
```

#### Method to update an existing ICRC-7 collection's metadata

```candid "Methods" +=
icrcxx_updateCollection : (record {
  collectionId: nat;
  newMetadata: record {
    collectionName: opt text;
    symbol: opt text;
    image: opt blob;
    description: opt text;
  };
}) -> variant { 
 Ok: nat;      // collectionId
 Err: Error; 
};
```

#### Method to delete an NFT collection

```candid "Methods" +=
icrcxx_deleteCollection : (collectionId: nat) -> variant { 
 Ok: nat;       // collectionId
 Err: Error; };
```

### 5. Events (for future implementation of event system):

- **Mint**: Triggered when a new token is minted. Contains `badgeId`, `nftAddress`, and `nftTokenId`.
- **CollectionCreated**: Triggered upon the creation of a new collection. Contains the collection identifier and metadata.
- **CollectionUpdated**: Triggered upon updating a collection's metadata. Contains the collection identifier and the new metadata.
- **CollectionDeleted**: Triggered upon the deletion of a collection. Contains the identifier of the deleted collection.

---

The ICRC-XX extension provides a some functions for creating non-transferable tokens on the Internet Computer, considering the features and requirements of ICRC-7.
|ICRC|Title|Author|Discussions|Status|Type|Category|Created|
|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
|7ext|Dynamic Soulbound Token Extention|Ilia Agafonov (@ilialor)|--|Draft|Extention|ICRC-7|2023-10-14|

# !!!!Draft!!! ICRC-7 Extention

## ICRC-7 Dynamic Soulbound Token Extention (ICRC7-dSBT)

### 1. Overview:

ICRC7-dSBT is an extension of the ICRC-7 standard. This extension implements the "soul binding" feature, which allows tokens to be bound to the user when they are minted and prevent their subsequent transfer.

### 2. Data:

- **Account**: An account that can have multiple sub-accounts. Each sub-account is identified by a 32-byte string.

### 3. Token Management Methods:

#### Method to retrieve the URI containing collection information

```candid "Methods" +=
icrc7_collectionUri : (record {
  collectionId: text;
}) -> record {
  status: text;
  collectionUri: text;
};
```

#### Method to retrieve the URI containing specific token instance information

```candid "Methods" +=
icrc7_badgeUri : (record {
  badgeId: text;
}) -> record {
  status: text;
  badgeUri: text;
};
```

#### Method to retrieve the metadata format of the token

```candid "Methods" +=
icrc7_metadataFormat : () -> record {
  status: text;
  format: text;  // e.g., "json", "xml", etc.
};
```

#### Method to check if a token is locked, preventing it from being transferred

```candid "Methods" +=
icrc7_locked : (record {
  badgeId: text;
}) -> record {
  status: text;
  locked: bool;
};
```

#### Method to lock a token, making it non-transferable

```candid "Methods" +=
icrc7_lock : (record {
  badgeId: text;
}) -> record {
  status: text;
  message: text;
};
```

#### Method to unlock a token, allowing it to be transferred

```candid "Methods" +=
icrc7_unlock : (record {
  badgeId: text;
}) -> record {
  status: text;
  message: text;
};
```

### 4. Collection Management Methods:

####  Creates a new ICRC-7 collection.

```candid "Methods" +=
icrc7_createCollection : (record {
  metadata: record {
    collectionName: text;
    symbol: text;
    image: opt blob;
    description: opt text;
  };
}) -> record {
  status: text;
  collectionId: text;
  message: text;
};
```

#### Method to update an existing NFT collection's metadata

```candid "Methods" +=
icrc7_updateCollection : (record {
  collectionId: text;
  newMetadata: record {
    collectionName: opt text;
    symbol: opt text;
    image: opt blob;
    description: opt text;
  };
}) -> record {
  status: text;
  message: text;
};
```

#### Method to delete an NFT collection

```candid "Methods" +=
icrc7_deleteCollection : (record {
  collectionId: text;
}) -> record {
  status: text;
  message: text;
};
```

### 5. Events (for future implementation of event system):

- **Mint**: Triggered when a new token is minted. Contains `badgeId`, `nftAddress`, and `nftTokenId`.
- **CollectionCreated**: Triggered upon the creation of a new collection. Contains the collection identifier and metadata.
- **CollectionUpdated**: Triggered upon updating a collection's metadata. Contains the collection identifier and the new metadata.
- **CollectionDeleted**: Triggered upon the deletion of a collection. Contains the identifier of the deleted collection.

---

The ICRC7-dSBT extension provides a some functions for creating non-transferable tokens on the Internet Computer, considering the features and requirements of ICRC-7.
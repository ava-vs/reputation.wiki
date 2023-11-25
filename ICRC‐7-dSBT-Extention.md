|ICRC|Title|Author|Discussions|Status|Type|Category|Created|
|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
|7ext|Soulbound Token Extention|Ilia Agafonov (@ilialor)|--|Draft|Extention|ICRC-7|2023-10-14|

# !!!!Draft!!! ICRC-7 Extension

## ICRC-7ext Dynamic Soulbound Token Extension (ICRC7ext-dSBT)

### 1. Overview:

ICRC7ext-dSBT is an extension of the ICRC-7 standard. This extension implements the Soul Binding feature and related functionality.

It allows tokens to be locked to the user when they are minted and prevents them from being transferred later.

Dynamic means that it is possible to change metadata without re-mining the token. 

More flexible collections are also added with this extension.

### 2. Data:

- **Account**: An account that can have multiple sub-accounts. Each sub-account is identified by a 32-byte string.

### 3. Token Management Methods:

#### Method to retrieve the URI containing collection information

Optional method for pre-formatted collections.

```candid "Methods" +=
collectionUri : (collectionId: nat) -> variant { Ok: text; Err: Error; };
```

#### Method to retrieve the URI containing specific token instance information

The method returns the badge format and content.

```candid "Methods" +=
badge : (tokenId: nat) -> variant { Ok: [(text, text)]; Err: Error; };
```

#### Method to retrieve the metadata format of the token

Token can be pre-formatted for nice visualization.

```candid "Methods" +=
badge_format : (tokenId: nat) -> variant { 
  Ok: text;   // custom format type such as "ava", "agorapp", "dfinity", etc.
  Err: Error; 
};
```

#### Preventing token from being transferred

The burn method should be implemented instead of ircr7_transfer method.

```candid "Methods" +=
burn : (tokenId: nat) -> variant { 
 Ok: nat;     // tokenId
 Err: Error; 
};  
```


### 4. Collection Management Methods:

####  Creates a new ICRC-7ext collection.

```candid "Methods" +=
createCollection : (record {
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

#### Method to update an existing ICRC-7ext collection's metadata

```candid "Methods" +=
updateCollection : (record {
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

#### Method to delete an ICRC7ext collection

```candid "Methods" +=
deleteCollection : (collectionId: nat) -> variant { 
 Ok: nat;       // collectionId
 Err: Error; };
```

#### Method to add token to collection

```candid "Methods" +=
addToCollection: (collectionId: nat, tokenId: nat) -> variant { 
 Ok: (nat, nat);      // collectionId, tokenId
 Err: Error; 
};
```

#### Method to remove token from collection

```candid "Methods" +=
removeFromCollection: (collectionId: nat, tokenId: nat) -> variant { 
 Ok: (nat, nat);      // collectionId, tokenId
 Err: Error; 
};
```

### 5. Events:

- **CreateEvent**: Triggered when a new event is created. A simple event to use as a flag.
- **BurnEvent**: Triggered when the SBT token is burned. Contains tokenId and map with necessary information.
- **CollectionCreated**: Triggered upon the creation of a new collection. Contains the collection identifier and metadata.
- **CollectionUpdated**: Triggered upon updating a collection's metadata. Contains the collection identifier and the new metadata.
- **CollectionDeleted**: Triggered upon the deletion of a collection. Contains the identifier of the deleted collection.
- **AddToCollection**: Triggered upon the adding token to existing collection. Contains the collection identifier and tokenId.
- **RemoveFromCollection**: Triggered upon the removing token from collection. Contains the collection identifier and tokenId.

#### Reputational Events

- **InstantReputationUpdateEvent**: This event must contain some information about the amount and basis for the immediate change in reputation.
- **AwaitingReputationUpdateEvent**: This event should contain some information about the basis for the subsequent reputation change.
- **NewRegistrationEvent**: This event must contain a principal to register in the reputation system.

---

The ICRC-7ext extension provides a some functions for creating non-transferable tokens on the Internet Computer, considering the features and requirements of ICRC-7.

#### SBT Sample

See [SBT Badge](https://github.com/ava-vs/reputation/wiki/Badges)
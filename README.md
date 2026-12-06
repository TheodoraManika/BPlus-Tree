# B+ Tree Database Implementation

A C implementation of a **B+ tree** for storing and indexing records in files, built on top of a block-level buffer library (BF) for disk I/O.

## Components

### `bplus_file_funcs.c`: file-level operations
- `bplus_create_file()`: create a new database file
- `bplus_open_file()`: open an existing file
- `bplus_close_file()`: close a file and save its metadata
- `bplus_record_insert()`: insert a record into the tree
- `bplus_record_find()`: look up a record by key

Key features: recursive tree traversal, automatic node splitting when a node fills up, metadata management (root, height, schema), and disk I/O through the BF (Buffer Frame) library.

### `bplus_index_node.c`: internal (index) nodes
- `indexnode_init()`, `indexnode_get_key()`, `indexnode_set_key()`
- `indexnode_get_pointer()` / `indexnode_set_pointer()`: child pointers
- `indexnode_add_key_pointer()`: add a key/pointer pair
- `indexnode_find_child()`: choose the child to descend into for a key
- `indexnode_split()`: split a full index node

```c
typedef struct {
  int num_keys;     // number of keys
  int is_leaf;      // is this a leaf node?
  int max_keys;     // maximum number of keys
  char data[...];   // keys and pointers
} BPlusIndexNode;
```

### `bplus_datanode.c`: leaf (data) nodes
- `datanode_init()`, `datanode_get_num_records()`
- `datanode_get_record()`, `datanode_set_record()`, `datanode_add_record()`
- `datanode_split()`: split a full data node
- `datanode_get_next_leaf()` / `datanode_set_next_leaf()`: leaf links

```c
typedef struct {
  int num_records;  // number of records
  int next_leaf;    // next leaf (-1 if last)
  int prev_leaf;    // previous leaf
  char data[...];   // records
} BPlusDataNode;
```

## How it works

### File layout
- **Block 0:** metadata (root block ID, tree height, schema)
- **Block 1 onwards:** index and data nodes

### Insertion
1. If the tree is empty, create the initial nodes.
2. Traverse from the root to the right leaf.
3. Insert the record, keeping keys sorted.
4. If a node is full, split it and push a key up to the parent.

### Lookup
1. Start at the root.
2. Follow keys down the tree.
3. Search inside the leaf.
4. Return the result.

### Node capacity
- **Data node:** `(BF_BLOCK_SIZE - 3*sizeof(int)) / sizeof(Record)` records
- **Index node:** `(BF_BLOCK_SIZE - 2*sizeof(int) - sizeof(int)) / (2*sizeof(int))` keys

### Splitting
- **Full leaf:** divide the records and push the middle key up.
- **Full index node:** divide the keys and push the middle key to the parent.
- **Root split:** create a new root and increase the tree height.

```
insert_record
├── if tree is empty: create initial structure
├── insert_recursive
│   ├── leaf: insert_into_leaf
│   │   ├── find the sorted position
│   │   ├── if full: split + recursive insert
│   │   └── otherwise: plain insert
│   └── index node: descend into the right child
└── if the root was split: create a new root
```

## Key structures

```c
typedef struct {
  int root_block;       // root block ID
  int height;           // tree height
  int file_desc;        // file descriptor
  TableSchema schema;   // table schema
} BPlusMeta;

typedef struct {
  FieldValue values[MAX_ATTRIBUTES];  // field values
} Record;
```

## Usage

```c
// Create a database
TableSchema schema = {...};
bplus_create_file(&schema, "database.db");

// Open / close
int file_desc;
BPlusMeta *metadata;
bplus_open_file("database.db", &file_desc, &metadata);
// ... operations ...
bplus_close_file(file_desc, metadata);

// Insert
Record record = {...};
bplus_record_insert(file_desc, metadata, &record);

// Find
Record *result = NULL;
bplus_record_find(file_desc, metadata, key, &result);
```

## Dependencies

- **BF (Buffer Frame) library:** disk block management with LRU caching
- **Standard C library:** `stdio`, `stdlib`, `string`

## Implementation notes

- All nodes are stored in blocks of the file.
- Metadata in block 0 is updated after splits.
- Records are stored in a schema-flexible layout.
- Leaves are linked to support sequential access.

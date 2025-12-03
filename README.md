# LSM-Tree Storage Engine: 4-Week Implementation Plan

A comprehensive day-by-day guide for building a fully functional LSM-Tree storage engine from scratch.

---

## Overview

**Goal:** Build a working LSM-Tree storage engine with proper architecture, crash recovery, compaction, and query optimizations.

**Philosophy:** Focus on correctness and deep understanding over performance. Iterate fast, test thoroughly, understand every component.

---

## Week 1: Foundations — Memtable & Write-Ahead Log

### Learning Objectives
- Master in-memory sorted data structures
- Understand durability guarantees through WAL
- Learn binary serialization fundamentals

---

### Day 1: Skip List Theory & Design

**Morning Study**
- [ ] Read about skip list structure and probabilistic balancing
- [ ] Understand insertion, deletion, and search algorithms
- [ ] Compare skip lists vs balanced trees (RB-tree, AVL-tree)
- [ ] Study why LevelDB chose skip lists over trees

**Afternoon Tasks**
- [ ] Design your skip list node structure
- [ ] Plan the level probability distribution (typically p=0.5)
- [ ] Document the expected time complexities
- [ ] Sketch the memory layout of your skip list

**Evening Review**
- [ ] Write down three advantages of skip lists for LSM-trees
- [ ] Identify potential memory fragmentation concerns

---

### Day 2: Skip List Implementation

**Morning Tasks**
- [ ] Implement skip list node creation
- [ ] Implement insertion with random level generation
- [ ] Implement search operation

**Afternoon Tasks**
- [ ] Implement deletion operation
- [ ] Implement forward iteration (range scan support)
- [ ] Add size tracking

**Evening Tasks**
- [ ] Write unit tests for all operations
- [ ] Test edge cases: empty list, single element, duplicates
- [ ] Verify iteration order is sorted

---

### Day 3: Memtable Design

**Morning Study**
- [ ] Understand memtable lifecycle: active → immutable → flushed
- [ ] Study memory budget management
- [ ] Learn about concurrent access patterns

**Afternoon Tasks**
- [ ] Design memtable interface (put, get, delete, scan)
- [ ] Implement memtable wrapper around skip list
- [ ] Add byte size tracking for flush threshold
- [ ] Implement the "freeze" operation (make immutable)

**Evening Tasks**
- [ ] Plan how multiple memtables will be managed
- [ ] Document the memtable state machine
- [ ] Test memtable operations thoroughly

---

### Day 4: WAL Theory & Design

**Morning Study**
- [ ] Understand why WAL is necessary for durability
- [ ] Learn append-only file semantics
- [ ] Study record framing techniques (length-prefixing)
- [ ] Deep dive into fsync semantics and guarantees

**Afternoon Study**
- [ ] Learn about partial write scenarios
- [ ] Understand checksums for corruption detection
- [ ] Study CRC32C algorithm basics
- [ ] Plan log record format

**Evening Tasks**
- [ ] Design WAL record structure on paper
- [ ] Document crash scenarios and recovery strategies
- [ ] Decide on checksum algorithm

---

### Day 5: WAL Implementation — Writing

**Morning Tasks**
- [ ] Implement WAL record serialization
- [ ] Implement length-prefixing for records
- [ ] Add CRC32C checksum computation

**Afternoon Tasks**
- [ ] Implement WAL file writer
- [ ] Implement append operation with proper fsync
- [ ] Add batch write support for efficiency

**Evening Tasks**
- [ ] Test write operations
- [ ] Verify file format by manual inspection
- [ ] Test fsync behavior

---

### Day 6: WAL Implementation — Recovery

**Morning Tasks**
- [ ] Implement WAL record deserialization
- [ ] Implement checksum verification
- [ ] Handle corrupted/partial records gracefully

**Afternoon Tasks**
- [ ] Implement log replay logic
- [ ] Build memtable from WAL on startup
- [ ] Handle multiple WAL files

**Evening Tasks**
- [ ] Write crash simulation tests
- [ ] Test recovery with corrupted records
- [ ] Test recovery with partial writes

---

### Day 7: Serialization & Integration

**Morning Study**
- [ ] Learn varint encoding (protobuf style)
- [ ] Understand zig-zag encoding for signed integers
- [ ] Study prefix compression for keys

**Afternoon Tasks**
- [ ] Implement varint encoding/decoding
- [ ] Create key-value serialization utilities
- [ ] Integrate WAL with memtable operations

**Evening Tasks**
- [ ] End-to-end test: write → crash → recover → verify
- [ ] Document Week 1 architecture
- [ ] Review and refactor code

---

## Week 2: SSTable Format & Disk Storage

### Learning Objectives
- Design and implement immutable on-disk sorted files
- Understand block-based file organization
- Implement efficient range queries on disk

---

### Day 8: SSTable Architecture Study

**Morning Study**
- [ ] Read LevelDB SSTable format documentation
- [ ] Understand block-based file organization
- [ ] Study data blocks vs meta blocks vs index blocks
- [ ] Learn about footer structure

**Afternoon Study**
- [ ] Understand why ~4KB block size is common
- [ ] Study block compression options (Snappy, zstd)
- [ ] Learn about block handles (offset + size)
- [ ] Plan your SSTable layout

**Evening Tasks**
- [ ] Draw complete SSTable file layout diagram
- [ ] Document block types and their purposes
- [ ] Decide on initial block size

---

### Day 9: Data Block Implementation

**Morning Tasks**
- [ ] Design data block format
- [ ] Implement key-value pair encoding within blocks
- [ ] Add restart points for binary search within block

**Afternoon Tasks**
- [ ] Implement data block builder (accumulate entries)
- [ ] Implement block finalization (add trailer)
- [ ] Add optional compression support

**Evening Tasks**
- [ ] Test block building with various data sizes
- [ ] Verify restart point functionality
- [ ] Test compression/decompression

---

### Day 10: Data Block Reading

**Morning Tasks**
- [ ] Implement data block reader
- [ ] Implement binary search within block using restart points
- [ ] Implement block iterator

**Afternoon Tasks**
- [ ] Add block checksum verification on read
- [ ] Implement decompression on read
- [ ] Optimize for sequential iteration

**Evening Tasks**
- [ ] Test point lookups within blocks
- [ ] Test range scans within blocks
- [ ] Benchmark block read performance

---

### Day 11: Index Block Implementation

**Morning Study**
- [ ] Understand index block structure
- [ ] Learn about separator key selection
- [ ] Study two-level index for large files

**Afternoon Tasks**
- [ ] Implement index block builder
- [ ] Store last key of each data block + block handle
- [ ] Implement index block reader

**Evening Tasks**
- [ ] Test index block accuracy
- [ ] Verify correct block location for any key
- [ ] Document index block format

---

### Day 12: SSTable Writer

**Morning Tasks**
- [ ] Implement SSTable builder class
- [ ] Accumulate entries and flush data blocks
- [ ] Build index block as data blocks complete

**Afternoon Tasks**
- [ ] Write footer with magic number and offsets
- [ ] Implement file finalization
- [ ] Add file-level metadata (min key, max key, entry count)

**Evening Tasks**
- [ ] Test SSTable creation from memtable
- [ ] Verify file format correctness
- [ ] Test with various data volumes

---

### Day 13: SSTable Reader

**Morning Tasks**
- [ ] Implement SSTable opening (read footer, index)
- [ ] Implement point lookup using index
- [ ] Load correct data block for key

**Afternoon Tasks**
- [ ] Implement SSTable iterator
- [ ] Support seeking to specific key
- [ ] Implement range scan

**Evening Tasks**
- [ ] Test point lookups across multiple SSTables
- [ ] Test range queries
- [ ] Verify iterator correctness

---

### Day 14: Flush Pipeline Integration

**Morning Tasks**
- [ ] Implement memtable to SSTable flush
- [ ] Assign proper sequence numbers
- [ ] Handle immutable memtable handoff

**Afternoon Tasks**
- [ ] Implement SSTable manifest/catalog
- [ ] Track active SSTables in memory
- [ ] Implement WAL cleanup after successful flush

**Evening Tasks**
- [ ] End-to-end test: write → flush → read from SSTable
- [ ] Test multiple flush cycles
- [ ] Document Week 2 architecture

---

## Week 3: Compaction & Crash Recovery

### Learning Objectives
- Implement merge-sort based compaction
- Handle tombstones and deletions properly
- Build robust crash recovery

---

### Day 15: Compaction Theory

**Morning Study**
- [ ] Understand write amplification deeply
- [ ] Understand read amplification deeply
- [ ] Understand space amplification deeply
- [ ] Study trade-offs between amplification types

**Afternoon Study**
- [ ] Learn size-tiered compaction strategy
- [ ] Learn leveled compaction strategy
- [ ] Compare strategies: when to use which
- [ ] Study RocksDB compaction improvements

**Evening Tasks**
- [ ] Decide which strategy to implement first
- [ ] Document compaction trigger conditions
- [ ] Plan compaction file selection algorithm

---

### Day 16: Merge Iterator

**Morning Tasks**
- [ ] Design multi-way merge iterator
- [ ] Implement iterator heap/priority queue
- [ ] Handle duplicate keys across iterators

**Afternoon Tasks**
- [ ] Implement proper key comparison with sequence numbers
- [ ] Ensure newest version wins on duplicates
- [ ] Test merge correctness

**Evening Tasks**
- [ ] Benchmark merge iterator performance
- [ ] Test with many input iterators
- [ ] Handle edge cases

---

### Day 17: Tombstone Handling

**Morning Study**
- [ ] Understand tombstone representation
- [ ] Learn when tombstones can be dropped
- [ ] Study snapshot interaction with tombstones

**Afternoon Tasks**
- [ ] Implement tombstone markers in memtable
- [ ] Propagate tombstones through flush
- [ ] Implement tombstone filtering in compaction

**Evening Tasks**
- [ ] Test delete followed by get
- [ ] Test tombstone propagation
- [ ] Verify tombstones hide older values

---

### Day 18: Size-Tiered Compaction

**Morning Tasks**
- [ ] Implement SSTable size tracking
- [ ] Implement tier assignment logic
- [ ] Implement compaction trigger detection

**Afternoon Tasks**
- [ ] Implement file selection for compaction
- [ ] Implement compaction execution (merge → new SSTable)
- [ ] Handle compaction output placement

**Evening Tasks**
- [ ] Test compaction trigger conditions
- [ ] Verify data integrity after compaction
- [ ] Test concurrent reads during compaction

---

### Day 19: Leveled Compaction

**Morning Tasks**
- [ ] Implement level assignment
- [ ] Implement level size limits
- [ ] Implement compaction picking for levels

**Afternoon Tasks**
- [ ] Implement overlapping file detection
- [ ] Implement level-to-level compaction
- [ ] Handle compaction output splitting

**Evening Tasks**
- [ ] Test level progression
- [ ] Verify read amplification reduction
- [ ] Compare with size-tiered results

---

### Day 20: Manifest & Crash Recovery

**Morning Study**
- [ ] Understand manifest file purpose
- [ ] Study version edit records
- [ ] Learn about atomic manifest updates

**Afternoon Tasks**
- [ ] Implement manifest writing
- [ ] Record all SSTable additions/deletions
- [ ] Implement manifest replay on startup

**Evening Tasks**
- [ ] Test crash during compaction
- [ ] Test crash during flush
- [ ] Verify consistent state after recovery

---

### Day 21: Background Compaction & Concurrency

**Morning Tasks**
- [ ] Implement background compaction thread/process
- [ ] Add compaction scheduling logic
- [ ] Implement rate limiting for compaction

**Afternoon Tasks**
- [ ] Implement reader/writer synchronization
- [ ] Protect against reading deleted files
- [ ] Implement file reference counting

**Evening Tasks**
- [ ] Stress test concurrent reads + compaction
- [ ] Test write throttling under heavy compaction
- [ ] Document Week 3 architecture

---

## Week 4: Query Optimizations & Benchmarking

### Learning Objectives
- Implement Bloom filters for read optimization
- Build effective caching layer
- Establish comprehensive testing and benchmarking

---

### Day 22: Bloom Filter Theory

**Morning Study**
- [ ] Understand Bloom filter data structure
- [ ] Learn optimal hash function count formula
- [ ] Study false positive rate mathematics
- [ ] Understand bits-per-key trade-off

**Afternoon Study**
- [ ] Learn about blocked Bloom filters
- [ ] Study cache-efficient Bloom variants
- [ ] Plan Bloom filter integration points

**Evening Tasks**
- [ ] Calculate optimal parameters for your use case
- [ ] Design Bloom filter interface
- [ ] Document expected false positive rates

---

### Day 23: Bloom Filter Implementation

**Morning Tasks**
- [ ] Implement basic Bloom filter structure
- [ ] Implement multiple hash functions
- [ ] Implement add operation

**Afternoon Tasks**
- [ ] Implement membership test operation
- [ ] Implement serialization for SSTable storage
- [ ] Implement deserialization

**Evening Tasks**
- [ ] Test false positive rate empirically
- [ ] Verify no false negatives
- [ ] Benchmark filter operations

---

### Day 24: Bloom Filter Integration

**Morning Tasks**
- [ ] Add Bloom filter building during SSTable creation
- [ ] Store Bloom filter as filter block in SSTable
- [ ] Load Bloom filter on SSTable open

**Afternoon Tasks**
- [ ] Integrate Bloom check before data block reads
- [ ] Skip SSTables that definitely don't contain key
- [ ] Measure read path improvement

**Evening Tasks**
- [ ] Test end-to-end with Bloom filters
- [ ] Verify correctness (no missed keys)
- [ ] Benchmark read performance improvement

---

### Day 25: Block Cache Theory & Design

**Morning Study**
- [ ] Learn LRU cache algorithm
- [ ] Learn LFU cache algorithm
- [ ] Study ARC (Adaptive Replacement Cache)
- [ ] Understand cache sizing strategies

**Afternoon Study**
- [ ] Learn about cache sharding for concurrency
- [ ] Study hot set prediction
- [ ] Plan cache eviction policies

**Evening Tasks**
- [ ] Decide on cache algorithm
- [ ] Design cache interface
- [ ] Plan memory budget allocation

---

### Day 26: Block Cache Implementation

**Morning Tasks**
- [ ] Implement LRU cache structure
- [ ] Implement get operation with promotion
- [ ] Implement put with eviction

**Afternoon Tasks**
- [ ] Add cache size limiting
- [ ] Implement cache statistics tracking
- [ ] Add cache hit/miss metrics

**Evening Tasks**
- [ ] Test cache correctness
- [ ] Test eviction behavior
- [ ] Verify memory limits honored

---

### Day 27: Cache Integration & Index Caching

**Morning Tasks**
- [ ] Integrate block cache into SSTable reader
- [ ] Cache data blocks on read
- [ ] Implement cache key scheme (file + block offset)

**Afternoon Tasks**
- [ ] Pin index blocks in cache
- [ ] Pin Bloom filter blocks in cache
- [ ] Implement tiered caching priority

**Evening Tasks**
- [ ] Benchmark cached vs uncached reads
- [ ] Test cache under memory pressure
- [ ] Tune cache parameters

---

### Day 28: Testing Infrastructure

**Morning Tasks**
- [ ] Implement randomized correctness tests
- [ ] Build crash test framework
- [ ] Implement WAL recovery stress tests

**Afternoon Tasks**
- [ ] Implement compaction correctness tests
- [ ] Build data integrity verification
- [ ] Add fuzzing for edge cases

**Evening Tasks**
- [ ] Run extended test suites
- [ ] Fix any discovered bugs
- [ ] Document test coverage

---

### Day 29: Benchmarking

**Morning Tasks**
- [ ] Design benchmark suite
- [ ] Implement write throughput benchmark
- [ ] Implement read throughput benchmark

**Afternoon Tasks**
- [ ] Implement mixed workload benchmark
- [ ] Implement range scan benchmark
- [ ] Compare against baseline (dict, sqlite)

**Evening Tasks**
- [ ] Profile hot spots
- [ ] Identify optimization opportunities
- [ ] Document benchmark results

---

### Day 30: Final Integration & Documentation

**Morning Tasks**
- [ ] Final code review and cleanup
- [ ] Ensure all components integrate properly
- [ ] Fix any remaining bugs

**Afternoon Tasks**
- [ ] Write architecture documentation
- [ ] Document public API
- [ ] Create usage examples

**Evening Tasks**
- [ ] Final end-to-end testing
- [ ] Write project retrospective
- [ ] Plan future improvements

---

## Quick Reference Checklists

### Core Components Completion

- [ ] Skip List
- [ ] Memtable
- [ ] Write-Ahead Log
- [ ] SSTable Writer
- [ ] SSTable Reader
- [ ] Merge Iterator
- [ ] Size-Tiered Compaction
- [ ] Leveled Compaction
- [ ] Manifest/Recovery
- [ ] Bloom Filters
- [ ] Block Cache

### Key Concepts Mastery

- [ ] Write amplification
- [ ] Read amplification
- [ ] Space amplification
- [ ] fsync semantics
- [ ] Crash consistency
- [ ] Tombstone lifecycle
- [ ] Sequence numbers
- [ ] Block compression
- [ ] False positive math
- [ ] Cache replacement policies

### Testing Milestones

- [ ] Unit tests for all components
- [ ] Integration tests for full pipeline
- [ ] Crash recovery tests
- [ ] Concurrent access tests
- [ ] Performance benchmarks
- [ ] Comparison benchmarks

---

## Recommended Reading Order

1. **LevelDB Implementation Notes** — Start here for architecture overview
2. **RocksDB Wiki** — Compaction strategies and optimizations
3. **"Designing Data-Intensive Applications" Chapter 3** — LSM concepts
4. **Skip List Paper** (Pugh, 1990) — Original skip list design
5. **Bloom Filter Paper** — Mathematical foundations
6. **LevelDB Source Code** — Reference implementation

---

## Success Criteria

By the end of Week 4, you should have:

1. A working storage engine that survives crashes
2. Efficient reads via Bloom filters and caching
3. Background compaction keeping space under control
4. Comprehensive tests proving correctness
5. Benchmarks showing performance characteristics
6. Deep understanding of every component

---

*This plan assumes dedicated full-time effort. Adjust timeline as needed for your schedule.*

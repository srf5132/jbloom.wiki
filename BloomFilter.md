## `public class BloomFilter`

A Bloom Filter is a probabilistic data structure that utilizes hashing algorithms to create a representation of a set. It can't produce a false negative but it has some controllable chance of producing a false positive because of the nature of finite hashes and finite bit vectors. This implementation is based on the dynamic-pybloom library from python (https://github.com/srf5132/dynamic-pybloom), and is interoperable with it through the toString and fromString methods

## `public BloomFilter(int capacity, double error_rate) throws NoSuchAlgorithmException`

Creates a standard BloomFilter object

 * **Parameters:**
   * `capacity` — the desired maximum capacity for the bloom filter, will be statically set
   * `error_rate` — the desired maximum error rte of the filter
 * **Exceptions:** `NoSuchAlgorithmException` — (for the hashfn, in practice this should never be thrown)

## `public BloomFilter(int capacity) throws NoSuchAlgorithmException`

Creates a standard BloomFilter object with error rate of 0.001

 * **Parameters:** `capacity` — the desired maximum capacity for the bloom filter, will be statically set
 * **Exceptions:** `NoSuchAlgorithmException` — (for the hashfn, in practice this should never be thrown)

## `protected void setup(double error_rate, int num_slices, int bits_per_slice, int capacity, int count) throws NoSuchAlgorithmException`

Called to actually create the BloomFilter within the package

 * **Parameters:**
   * `error_rate` — 
   * `num_slices` — 
   * `bits_per_slice` — 
   * `capacity` — 
   * `count` — 
 * **Exceptions:** `NoSuchAlgorithmException` — 

## `public boolean has(String key) throws CloneNotSupportedException`

Lookup to see if a key is in the bloom filter

 * **Parameters:** `key` — 
 * **Returns:** True if in the filter, False if not in the filter with error_rate < the max fro the filter
 * **Exceptions:** `CloneNotSupportedException` — 

## `public boolean add(String key, boolean skip_check) throws CloneNotSupportedException, IndexOutOfBoundsException`

Add an element to the bloom filter. Flag skip check to put it in without checking if it is in it already first (only really useful for people building extensions on the bloom filter)

 * **Parameters:**
   * `key` — 
   * `skip_check` — 
 * **Returns:** True if it is already in, false if it was just added
 * **Exceptions:**
   * `CloneNotSupportedException` — 
   * `IndexOutOfBoundsException` — 

## `public boolean add(String key) throws CloneNotSupportedException, IndexOutOfBoundsException`

Add key to the bloom filter

 * **Parameters:** `key` — 
 * **Returns:** true if it was already in, false if it wasn't
 * **Exceptions:**
   * `CloneNotSupportedException` — 
   * `IndexOutOfBoundsException` — 

## `public BloomFilter clone()`

Clone the filter

 * **Returns:** cloned filter

## `public BloomFilter intersection(BloomFilter other)`

Form the intersection of the bloom filter

 * **Parameters:** `other` — 
 * **Returns:** this & other

## `public BloomFilter union(BloomFilter other)`

Form the union of two bloom filters

 * **Parameters:** `other` — 
 * **Returns:** this | other

## `public String toString()`

Stringify the bloom filter in a way that is compatible with the python version of the library

 * **Returns:** stringified bloom filter

## `public static BloomFilter fromString(String s) throws NoSuchAlgorithmException`

UnStringify a Stringified bloom filter s Used to import from python

 * **Parameters:** `s` — 
 * **Returns:** Bloom filter from that string
 * **Exceptions:** `NoSuchAlgorithmException` — 
## `public class DynamicBloomFilter`

A modification of the Bloom Filter that modifies it's size dynamically based on "base_capacity" sized bloom filters, up to some max capacity.

## `public DynamicBloomFilter(int base_capacity, int max_capacity, double error_rate)`

Creates a DynamicBloomFilter

 * **Parameters:**
   * `base_capacity` — capacity of each bloom filter in the filter
   * `max_capacity` — overall maximum capacity
   * `error_rate` — maximum error rte

## `public boolean has(String key) throws CloneNotSupportedException`

Lookup to see if a key is in the bloom filter

 * **Parameters:** `key` — 
 * **Returns:** True if in the filter, False if not in the filter with error_rate < the max fro the filter
 * **Exceptions:** `CloneNotSupportedException` — 

## `public boolean add(String key) throws CloneNotSupportedException, NoSuchAlgorithmException`

Add key to the bloom filter

 * **Parameters:** `key` — 
 * **Returns:** true if it was already in, false if it wasn't
 * **Exceptions:**
   * `CloneNotSupportedException` — 
   * `IndexOutOfBoundsException` — 

## `public DynamicBloomFilter union(DynamicBloomFilter other)`

Form the union of two bloom filters

 * **Parameters:** `other` — 
 * **Returns:** this | other

## `public DynamicBloomFilter intersection(DynamicBloomFilter other) throws NoSuchAlgorithmException`

Form the intersection of the bloom filter

 * **Parameters:** `other` — 
 * **Returns:** this & other

## `public String toString()`

Stringify the bloom filter in a way that is compatible with the python version of the library

 * **Returns:** stringified bloom filter

## `public static DynamicBloomFilter fromString(String s) throws NoSuchAlgorithmException`

UnStringify a Stringified bloom filter s Used to import from python

 * **Parameters:** `s` — 
 * **Returns:** Bloom filter from that string
 * **Exceptions:** `NoSuchAlgorithmException` — 
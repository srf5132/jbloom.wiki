## `public class HashFn`

Every Bloom Filter has a series of hash functions associated with it. HashFn implements that hash and allows the BloomFilter to carry it around with it Unfortunately a current limitation of java is 32 bit array indexing, so it won't be quite as robust as the python version

## `public HashFn(int num_slices, int num_bits) throws java.security.NoSuchAlgorithmException`

This is a HashFn container that generates the hash functions for the bloom filter in the same manner to that of the dynamic-pybloom library.

 * **Parameters:**
   * `num_slices` — 
   * `num_bits` — 
 * **Returns:** HashFn

## `public int[] hash(String key) throws java.lang.CloneNotSupportedException`

Hashes a key to perform a lookup in the bloom filter

 * **Parameters:** `key` — 
 * **Returns:** 1 hash for each of the segments of the bloom filter
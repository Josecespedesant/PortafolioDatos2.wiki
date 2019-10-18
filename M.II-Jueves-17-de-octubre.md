Se entregó el examen y dos quices.

Se retomó levemente el tema de los inodos.

# Algorítmos de compresión

* Bit-rate reduction involves encoding information using fewer bits than the original representation.
* Compression can be either lossy or lossless.
- Lossless compression reduces bits by identifying and eliminating statistical redundancy, no information is lost.
- Lossy compression reduces bits by identifying unnecessary information and removing it.
* The process of reducing the size of data file is referred to as data compression.
* Compression is useful because:
- It helps reduce resource usage, such as data storage space or transmission capacity.

## Lossy compression

* Lossy compression is compression in which some of the information from the original message sequence is lost.
* This means the original sequences cannot be regenerated from the compressed sequence.
* Lossy compression is the class of data encoding methods that uses inexact approximations to represent the content.
* Well-designed lossy compression technology often reduces file sizes significantly before degradation is noticed by the end-user.
* Lossy compression is mostly commonly used to compress multimedia data (audio, video and images), especially in applications such as streaming media.

## Lossless compression

* This algorithms that allows the original data to be perfectly reconstructed from the compressed data.

### Huffman code

* David Huffman developed the algorithm as a student in a class on information theory at MIT in 1950.
* The algorithm is now probably the most prevalently used component of compression algorithm, used as the back end of GZIP, JPEG and many other utilities.
* The idea behind Huffman coding is assign binary codes the most short as possible to those symbols that occur most frecuently in the data.
* Symbols infrequently binary codes will be assigned greater length.
* The Huffman algorithm build a binary tree, this tree is used to assign codes to the input symbols.
* A first pass on the compressed data is performed to obtain the statistics of symbols.
* Symbols are arranged in a list according to its probability. This ordered list symbols are the initial node to the tree construction.

1. If the list contains only one node, finish.
2. Select the two nodes (L and R) from the list with the smallest probabilities.
3. A new node (F) is created and build a subtree being F the father of L and R the left and right respectively children. The arc between the F and L nodes are labeled 0 and the arc between nodes F and R is labeled as one.
4. F is added to the sorted list, with the probability value equal to the sum of to L and R.

![](http://homes.sice.indiana.edu/yye/lab/teaching/spring2014-C343/images/Huffman-tree-Fig5.24.png)

## Huffman code (Decompression)
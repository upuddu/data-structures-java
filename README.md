# Data Structures in Java

A small collection of fundamental data-structure implementations written in Java.

## Overview

These implementations were written during coursework as exercises in building
common data structures from scratch in Java. Each folder is self-contained and
holds a single topic, kept close to its original form.

## Contents

| Folder                | Implements                                                                                     |
| --------------------- | ---------------------------------------------------------------------------------------------- |
| `linked-list/`        | A generic singly linked list (`LinkedList<T>`) that is `Iterable`, with insert, remove, find, index access, and array conversion. |
| `stack/`              | A generic LIFO stack (`Stack<T>`) backed by linked nodes, with `push`, `pop`, `peek`, and `isEmpty`. |
| `binary-tree/`        | A minimal generic binary tree (`BinaryTree<T>`) supporting manual node insertion and in-order traversal. |
| `binary-search-tree/` | A generic binary search tree (`BinarySearchTree<T extends Comparable<T>>`) extending a fuller `BinaryTree` base, with add, remove, find, balance, and traversals, plus a Swing-based tree visualizer and a `tester` entry point. |
| `misc/`               | `Main.java` from an AverageNum exercise: reads numbers from a file and prints their average and the elapsed time. |

## Requirements

- A Java Development Kit (JDK 8 or newer).

## Compiling and running an example

Each folder compiles independently. For example, to compile and run the stack:

```sh
cd stack
javac Stack.java
```

`Stack`, `LinkedList`, and `BinaryTree` are library classes without a `main`
method, so they are meant to be compiled and used from your own code.

The binary search tree ships with a runnable `tester` that builds a tree and
opens the visualizer:

```sh
cd binary-search-tree
javac tester.java utilities/*.java
java tester
```

The average example reads a file path hard-coded in `misc/Main.java`; edit that
path to point at a text file of numbers before running:

```sh
cd misc
javac Main.java
java Main
```

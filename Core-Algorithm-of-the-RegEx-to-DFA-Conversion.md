## Overview

Input String ⟶ Tokens ⟶ Abstract Syntax Tree ⟶ AST Functions ⟶ FollowPos ⟶ Nodes & Edges

## Input String
 - User inputs a regex string
 - Accepted characters only consist of these for now $+$ $|$ $.$ $*$ $($ $)$ $a$ $b$ 

## Tokens
 - The input string is then enclosed with open and closing parenthesis, which is then augmented with a concatenation with the EOS marker #

## Abstract Syntax Tree (AST)
 - The token list is then parsed into an abstract syntax tree
 - The parsing procedure considers operation precedence in the following descending order: $Kleene$ ⟶ $Concat$ ⟶ $Or$
 - In addition, parenthesized expressions are considered top priority

## AST Function
 - After generating an AST, different properties of each node are then calculated, which are the Nullable, FirstPos, & LastPos
 - Here is a table highlighting how to calculate each property:

![AST Functions](https://github.com/maxellmilay/finite-automata-visualizer/assets/82187749/3b35b31e-6fc3-4cb9-9b51-0a4432ae25a5)

## Followpos
 - After calulating for AST function, they will the be used to calculate followpos
 - Concat and Kleene nodes are the only nodes to consider in this process
 - Here are the rules in identifying followpos:
> 1. If $n$ is a Concat node with left child $c1$ and right child $c2$ and $i$ is a position in `lastpos(c1)`, then all positions in `firstpos(c2)` are in `followpos(i)`.
> 2. If $n$ is a Kleene node and $i$ is a position in `lastpos(n)`, then all positions in `firstpos(n)` are in `followpos(i)`.

## DFA
 - After generating the followpos table, it will then be used to identify the nodes to be created, followed by the edges (also referred to as links in the app)

1. The starting node of the diagram consists of the `firstpos(root)`

![image](https://github.com/maxellmilay/finite-automata-visualizer/assets/82187749/ad0f0c81-a064-42e9-b0d0-07b8fd3004bc)

2. For each followpos from the starting node, map it towards a node. Perform a union operation to the followpos of all nodes with the same transition

![image](https://github.com/maxellmilay/finite-automata-visualizer/assets/82187749/4c098e3d-11f1-4835-b26c-212dd7d96b75)

The DFA diagram will then look like this

![image](https://github.com/maxellmilay/finite-automata-visualizer/assets/82187749/9f8bfae3-0742-42b6-b572-a87b3f05654c)

3. The final state is the node having the # transition

![image](https://github.com/maxellmilay/finite-automata-visualizer/assets/82187749/5ee95443-b2d0-4b90-95b7-c7b6ef7f2d6e)

![image](https://github.com/maxellmilay/finite-automata-visualizer/assets/82187749/96cf1e65-6a29-4670-a3e0-28c63ad55af0)
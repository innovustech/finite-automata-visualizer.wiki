# Core Algorithm of the RegEx to DFA Conversion

Input String ⟶ Tokens ⟶ Abstract Syntax Tree ⟶ Nullable, FirstPos, & LastPos ⟶ FollowPos ⟶ Nodes & Edges

## Input String
 - User input a regex string
 - Accepted characters only consist of these for now $+$ $|$ $.$ $*$ $($ $)$ $a$ $b$ 

## Tokens
 - The input string is then augmented, enclosing it with open and closing parenthesis, followed by augmented a concatenation with the EOS marker #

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

### Nodes
> 1. The starting node of the diagram consists of the `firstpos(root)`
> 2. Check each followpos of the first diagram node. If it has an $a$ transition, append it to an $a$ list, whereas append it to a $b$ list of the transition is $b$
> 3. Check if each list


### Edges
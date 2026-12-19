# Copilot Instructions

RubyChain is a small graph library in plain Ruby.

## Structure

- `lib/vo`: data structures (`Graph`, `Vertex`, `Edge`, `AdjacencyMatrice`)
- `lib/io`: text file readers
- `lib/algorithm`: BFS, DFS, Kruskal, Prim
- `examples`: runnable scripts and sample graphs

## Conventions

- Constructors and most methods take an options hash merged over defaults.
- Load files with `require_relative`.
- An undirected edge is stored as two directed edges, one each way.
- Keep the existing public names, including `add_vertice` and `AdjacencyMatrice`.

## Context

- There is no test suite. Check changes by running the scripts from inside `examples/algorithm`.
- `Prim` needs the `PriorityQueue` gem, which does not compile on Ruby 3.4.
- `DepthSearch` is recursive, so very deep graphs can overflow the stack.
- Files in `examples/files` use CRLF line endings. Do not normalize them.

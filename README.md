# 💎⛓️ RubyChain

**Small graph algorithms in plain, readable Ruby.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Ruby](https://img.shields.io/badge/ruby-3.4-CC342D.svg?logo=ruby&logoColor=white)

```text
  (0)──1──(1)                          (0)──1──(1)
    ╲      │                                    │
     5     2              Kruskal ⇒             2
      ╲    │                                    │
       ╰──(2)──1.5──(3)                        (2)──1.5──(3)
```

## Quick start

```bash
git clone https://github.com/messeb/RubyChain.git
cd RubyChain
```

Save this as `demo.rb` in the project root and run `ruby demo.rb`:

```ruby
require_relative 'lib/vo/graph'
require_relative 'lib/algorithm/breadthsearch'
require_relative 'lib/algorithm/kruskal'

g = Graph.new
4.times { |i| g.add_vertice(value: i) }

[[0, 1, 1.0], [1, 2, 2.0], [0, 2, 5.0], [2, 3, 1.5]].each do |from, to, costs|
  g.add_edge(fromValue: from, toValue: to, costs: costs)
  g.add_edge(fromValue: to, toValue: from, costs: costs) # undirected = both ways
end

mst = Kruskal.new(graph: g).get_edges
puts mst.sum(&:costs) # => 4.5

order = BreadthSearch.new(graph: g).search(g.vertices[0])
puts order.map { |v| v.value.to_i }.inspect # => [0, 1, 2, 3]
```

## What's inside

| Algorithm | Class | Use it for |
| --- | --- | --- |
| Breadth-first search | `BreadthSearch` | Traversal, connected components |
| Depth-first search | `DepthSearch` | Traversal, connected components |
| Kruskal | `Kruskal` | Minimum spanning tree |
| Prim ⚠️ | `Prim` | Minimum spanning tree |

Load graphs from text files with `EdgeListReader` (edge lists, optional costs) or `AdjacencyMatriceReader` (adjacency matrices).

> ⚠️ `Prim` needs the [PriorityQueue](https://rubygems.org/gems/PriorityQueue) gem, which does not compile on Ruby 3.4. Use `Kruskal` there. Everything else runs without gems.

## Try the examples

Sample graphs with up to 200,000 edges are in [`examples/files`](examples/files). Run the scripts from their own folder:

```bash
cd examples/algorithm
ruby kruskal.rb                   # 999 Vertices, 286.7112 costs
ruby connected_components_dfs.rb  # 4 components
```

## Contributing

Ideas and fixes are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). Need help? See [SUPPORT.md](SUPPORT.md).

## License

[MIT](LICENSE) © Sebastian Messingfeld

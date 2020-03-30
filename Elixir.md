## iex
* Access results of previous commands: `v`
* Abort multi-line command without exiting: `#iex:break`

## Syntax
Anonymous Functions
```elixir
iex(13)> Enum.map([1,2,3], fn x -> x*x*x end) 
[1, 8, 27]
iex(14)> Enum.map([1,2,3], &(&1*&1*&1))      
[1, 8, 27]
iex(15)> Enum.map([1,2,3], &(:math.pow(&1,3) |> round))
[1, 8, 27]
```

# Docs
* [Underlying Regex Engine](http://erlang.org/doc/man/re.html#regexp_syntax)
## iex
* Access results of previous commands: `v`
* Abort multi-line command without exiting: `#iex:break`
* `:observer.start()`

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

## Interesting Snippets
```elixir
:timer.tc(fn ->
  for a <- 1..100, b <- 1..100, c <- 1..100, a*a + b*b == c*c, do: [a, b, c]
end) |> IO.inspect

# {30319,
#  [
#    [3, 4, 5],
#    [4, 3, 5],
#    [5, 12, 13],

:timer.tc(fn ->
  for a <- 1..100, b <- (a+1)..100, c <- (b+1)..100, a*a + b*b == c*c, do: [a, b, c]
end) |> IO.inspect

{5131,
#  [
#    [3, 4, 5],
#    [5, 12, 13],
```

Processes
```elixir
iex(3)> spawn Procs, :greeter, []
#PID<0.121.0>
iex(4)> pid = v(-1)
#PID<0.121.0>
iex(5)> send pid, "world"
Hello "world"
"world"
```

# Docs
* [Underlying Regex Engine](http://erlang.org/doc/man/re.html#regexp_syntax)
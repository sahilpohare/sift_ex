# SiftEx

MongoDB-style query filtering for Elixir collections.

SiftEx is an Elixir library inspired by [sift.js](https://github.com/crcn/sift.js) that brings MongoDB's powerful query syntax to Elixir. Filter lists, maps, and any enumerable with an expressive, familiar query language.

## Features

- **MongoDB-compatible query syntax** - Use the same operators you know from MongoDB
- **Type-safe** - Full Elixir typespecs and pattern matching
- **Comprehensive operators** - Support for comparison, logical, array, and special operators
- **Nested property access** - Query deeply nested maps with dot notation
- **Regex support** - Pattern matching with Elixir's `Regex` module
- **Date/Time support** - Compare `DateTime`, `NaiveDateTime`, and `Date` types
- **Well-tested** - 40+ tests covering all operators and edge cases

## Installation

Add `sift_ex` to your list of dependencies in `mix.exs`:

```elixir
def deps do
  [
    {:sift_ex, "~> 0.1.0"}
  ]
end
```

## Quick Start

```elixir
data = [
  %{name: "Alice", age: 30, city: "NYC"},
  %{name: "Bob", age: 25, city: "SF"},
  %{name: "Charlie", age: 35, city: "NYC"}
]

# Simple equality
SiftEx.filter(data, %{city: "NYC"})
# => [%{name: "Alice", ...}, %{name: "Charlie", ...}]

# Comparison operators
SiftEx.filter(data, %{age: %{"$gt" => 28}})
# => [%{name: "Alice", age: 30, ...}, %{name: "Charlie", age: 35, ...}]

# Multiple conditions
SiftEx.filter(data, %{city: "NYC", age: %{"$gte" => 30}})
# => [%{name: "Alice", ...}, %{name: "Charlie", ...}]
```

## Supported Operators

### Comparison Operators

- **`$eq`** - Equals (same as direct value)
  ```elixir
  SiftEx.filter(data, %{age: %{"$eq" => 30}})
  ```

- **`$ne`** - Not equals
  ```elixir
  SiftEx.filter(data, %{city: %{"$ne" => "NYC"}})
  ```

- **`$gt`** - Greater than
  ```elixir
  SiftEx.filter(data, %{age: %{"$gt" => 25}})
  ```

- **`$gte`** - Greater than or equal
  ```elixir
  SiftEx.filter(data, %{age: %{"$gte" => 30}})
  ```

- **`$lt`** - Less than
  ```elixir
  SiftEx.filter(data, %{age: %{"$lt" => 30}})
  ```

- **`$lte`** - Less than or equal
  ```elixir
  SiftEx.filter(data, %{age: %{"$lte" => 25}})
  ```

### Logical Operators

- **`$and`** - All conditions must match
  ```elixir
  SiftEx.filter(data, %{
    "$and" => [
      %{age: %{"$gte" => 25}},
      %{city: "NYC"}
    ]
  })
  ```

- **`$or`** - At least one condition must match
  ```elixir
  SiftEx.filter(data, %{
    "$or" => [
      %{age: %{"$lt" => 26}},
      %{city: "LA"}
    ]
  })
  ```

- **`$nor`** - No conditions match
  ```elixir
  SiftEx.filter(data, %{
    "$nor" => [
      %{city: "NYC"},
      %{city: "SF"}
    ]
  })
  ```

- **`$not`** - Negation
  ```elixir
  SiftEx.filter(data, %{age: %{"$not" => %{"$lt" => 30}}})
  ```

### Array Operators

- **`$in`** - Value in array
  ```elixir
  SiftEx.filter(data, %{city: %{"$in" => ["NYC", "LA", "SF"]}})
  ```

- **`$nin`** - Value not in array
  ```elixir
  SiftEx.filter(data, %{city: %{"$nin" => ["NYC"]}})
  ```

- **`$all`** - Array contains all values
  ```elixir
  SiftEx.filter(data, %{tags: %{"$all" => ["admin", "user"]}})
  ```

- **`$elemMatch`** - Array element matches query
  ```elixir
  data = [%{items: [%{id: 1, active: true}]}]
  SiftEx.filter(data, %{items: %{"$elemMatch" => %{id: 1, active: true}}})
  ```

- **`$size`** - Array has specific length
  ```elixir
  SiftEx.filter(data, %{tags: %{"$size" => 3}})
  ```

### Other Operators

- **`$exists`** - Field exists (not nil)
  ```elixir
  SiftEx.filter(data, %{email: %{"$exists" => true}})
  SiftEx.filter(data, %{phone: %{"$exists" => false}})
  ```

- **`$type`** - Type checking
  ```elixir
  SiftEx.filter(data, %{age: %{"$type" => "number"}})
  SiftEx.filter(data, %{name: %{"$type" => "string"}})
  # Supported types: "string", "number", "integer", "float",
  #                  "boolean", "map", "list", "atom", "date", "datetime", "nil"
  ```

- **`$mod`** - Modulus operation
  ```elixir
  SiftEx.filter(data, %{count: %{"$mod" => [5, 0]}})  # divisible by 5
  ```

- **`$regex`** - Regular expression matching
  ```elixir
  # Using Elixir regex
  SiftEx.filter(data, %{name: ~r/^[AB]/})

  # Using $regex operator
  SiftEx.filter(data, %{email: %{"$regex" => "@gmail\\.com$"}})
  ```

## Advanced Usage

### Nested Properties

Use dot notation to query nested maps:

```elixir
data = [
  %{user: %{profile: %{age: 30, verified: true}}},
  %{user: %{profile: %{age: 25, verified: false}}}
]

SiftEx.filter(data, %{"user.profile.age" => %{"$gt" => 28}})
# => [%{user: %{profile: %{age: 30, ...}}}]
```

### Complex Queries

Combine multiple operators for powerful filtering:

```elixir
data = [
  %{name: "Alice", age: 30, status: "active", tags: ["admin"]},
  %{name: "Bob", age: 25, status: "inactive", tags: ["user"]},
  %{name: "Charlie", age: 35, status: "active", tags: ["admin", "moderator"]}
]

SiftEx.filter(data, %{
  "$and" => [
    %{age: %{"$gte" => 25, "$lte" => 35}},
    %{status: "active"},
    %{tags: %{"$in" => ["admin"]}}
  ]
})
# => [%{name: "Alice", ...}, %{name: "Charlie", ...}]
```

### Utility Functions

SiftEx provides several utility functions beyond `filter/2`:

```elixir
data = [%{a: 1}, %{a: 2}, %{a: 3}]

# Test a single item
SiftEx.test(%{a: 1}, %{a: 1})  # => true

# Find first matching item
SiftEx.find(data, %{a: 2})  # => %{a: 2}

# Check if any match
SiftEx.any?(data, %{a: %{"$gt" => 2}})  # => true

# Check if all match
SiftEx.all?(data, %{a: %{"$gte" => 1}})  # => true

# Count matches
SiftEx.count(data, %{a: %{"$lt" => 3}})  # => 2

# Compile query for reuse
tester = SiftEx.compile(%{a: %{"$gt" => 1}})
tester.(%{a: 2})  # => true
tester.(%{a: 1})  # => false
```

## Architecture

SiftEx is built with three main modules:

- **`SiftEx`** - Main API and utility functions
- **`SiftEx.Query`** - Query parsing and matching logic
- **`SiftEx.Operators`** - Operator implementations

The library leverages Elixir's pattern matching and protocol system for extensible, type-safe query operations.

### Comparison with sift.js

SiftEx is inspired by [sift.js](https://github.com/crcn/sift.js) but adapted for Elixir's functional programming paradigm:

| Feature | sift.js | SiftEx |
|---------|---------|--------|
| Language | JavaScript/TypeScript | Elixir |
| Architecture | Operation classes with state | Pattern matching + pure functions |
| Extensibility | Custom operations via options | Protocol-based (future) |
| Type Safety | TypeScript generics | Dialyzer typespecs |
| Immutability | Depends on usage | Built-in (Elixir default) |

## Performance

SiftEx uses single-pass filtering with early termination where possible. All operations are implemented as pure functions without side effects.

For large datasets, consider:
- Using `SiftEx.compile/1` to create reusable query functions
- Leveraging `SiftEx.find/2` or `SiftEx.any?/2` for early termination
- Pre-filtering with simpler queries before complex ones

## Testing

Run the test suite:

```bash
mix test
```

SiftEx includes 40+ tests covering:
- All operators
- Nested property access
- Complex query combinations
- Edge cases and error handling

## License

MIT License - See LICENSE file for details

## Acknowledgments

Inspired by [sift.js](https://github.com/crcn/sift.js) by Craig Condon.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

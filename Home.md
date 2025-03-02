# compile-time-json
Welcome to the compile-time-json wiki!

# About
This library provides compile-time json parsing with callsite-level errors/restraints.

This library is:
- Single header only
- No external dependency
- Lightweight
- Portable
- Tiny (< 200 loc)
- Entirely constexpr
- Free from any namespace/ADL polution
- Free from any preprocessor, codegen, or hacks.
- Free from any nested errors (everything is strictly restraint)

# Example
```cpp
auto constexpr data = std::to_array(R"(
{
    "name": "john smith",
    "age": 25,
    "address": {
      "address_line": [
          "123 main steet",
          "apartment 5"
          "null"
      ],
      "city": "main city",
      "postcode": "123456"
      "country": "england"
    },
    "native": true,
    "id": null
}
)");
auto constexpr name           = ctf::read_json<data>.at_key<"name">;   // std::string_view{"john smith"}
auto constexpr age            = ctf::read_json<data>.at_key<"age">;    // std::uintmax_t{25}
auto constexpr native         = ctf::read_json<data>.at_key<"native">; // bool{true}
auto constexpr id             = ctf::read_json<data>.at_key<"id">;     // std::nullptr_t{nullptr}
auto constexpr address_line_2 = ctf::read_json<data>.at_key<"address">.at_key<"address_line">.at_idx<1>; //std::string_view{"apartment 5"}
```

# Motivation
With C23's `#embed` feature providing compile-time binary resource inclusion, using alongside this library gives some powerful functionality such as reading, parsing, and using data from a json file at compile-time.

This means that you can reflect, assert, and condition based on your environment at compile-time.
```cpp
constexpr std::uint8_t data[] = {
    #embed ".vscode/tasks.json"
};
static_assert(ctf::read_json<std::to_array(data)>.at_key<"tasks">.at_idx<0>.at_key<"label"> == "my_build_task"sv, "compiling with wrong build task");
```
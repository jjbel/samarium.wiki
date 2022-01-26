# `sm::math::Vector2_t`

## About

`Vector2_t` holds 2 values - an x and a y coordinate. It represents a mathematical vector, or arrow in space.

`Vector2` is a vector of doubles. As it is used frequently, it is a typedef for `Vector2_t<T>`

## Example

```cpp
auto vec = Vector2{2, 3};
fmt::print("Vector = {}", vec); // Vector = [2, 3]
```
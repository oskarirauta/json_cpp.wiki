json_cpp is a small C++ json library.<br>
It is built around std::variant and needs a relatively new compiler (c++17 or newer) - it's designed to follow usage of [SimpleJSON library](https://github.com/oskarirauta/SimpleJSON) although internally they work quite different.

Usage of library is very simple and straight-forward in my opinion.<br>
Problem with json_cpp is that when trying to read not existing key from object, it creates a new key with empty(null) value to it.<br>
Tools and [guidance](API#comparators) to avoid this though, are provided in the [API](API).

This page tracks status of papers aiming to update the released standard (high priority).

* [C++20 Backports from C++23 in Library Evolution](https://github.com/cplusplus/papers/issues?q=is%3Aissue+label%3ALEWG+label%3Ac%2B%2B20+label%3Ac%2B%2B23)
* [C++20 Backports from C++23 in Library](https://github.com/cplusplus/papers/issues?q=is%3Aissue+label%3ALWG+label%3Ac%2B%2B20+label%3Ac%2B%2B23)

## Papers

| Title | Changes | Observable Effects | Status |
|-------|------|------|--------------|
|[P2372](https://wg21.link/P2372): Fixing locale handling in chrono formatters | - Make chrono formatters locale dependent by default. <br/> - Add `L` specifier for chrono localized formatting. | - Output of chrono objects changes. | [LEWG](https://wg21.link/P2372) |
|[P2216](https://wg21.link/P2216): `std::format` improvements | - User code change from throwing to ill-formed, etc. <br/> - Reducing binary code size of `format_to`. | - Behavior of existing code. <br/> - Binary size. | [Voted into C++23](https://wg21.link/P2216/github) |
|[P2281](https://wg21.link/P2281): Clarifying range adaptor objects | - Make customization point objects invocable regardless of their value category or cv qualification. <br/> - Makes silent dangling of certain kinds of bound range adaptor arguments ill-formed. | - Behavior of existing code. | [Voted into C++23](https://wg21.link/P2281/github) |
|[P2328](https://wg21.link/P2328): `join_view` should join all views of ranges. | - `join_view` no longer default constructs the cached view when constructed. <br/> - `join_view` iterator increments no longer assigns to the inner view but destroys previous view and emplaces in place instead. | - Behaviour of existing code <br/>| [Voted into C++23](https://wg21.link/P2328/github) |
|[P2325](https://wg21.link/P2325): Views should not be required to be default constructible | - A change in [range.view] concept definition. <br/> - Change views in `ranges`. | - Behavior of existing code. <br/> | [Voted into C++23](https://wg21.link/P2325/github) |
|[P2210](https://wg21.link/P2210): Superior String Splitting | - A change in [range.split]. <br/> - Change views in `ranges::split_view`. | - Behavior of existing code. <br/> | [Voted into C++23](https://wg21.link/P2210/github) |
|[P2367](https://wg21.link/P2367): Remove misuses of list-initialization from Clause 24 | - Removes harmful uses of list initialization from a number of range adaptors. <br> - Implied ordering guarantees of some range adaptors change. | - Clarifies unclear specification. | [Voted into C++23](https://wg21.link/P2367) |
|[P2231](https://wg21.link/P2231): Missing `constexpr` in `optional` and `variant` | - Adds `constexpr` in missing places in `optional` and `variant` | - Doesn't affect existing code. | [Voted into C++23](https://wg21.link/P2231/github) |

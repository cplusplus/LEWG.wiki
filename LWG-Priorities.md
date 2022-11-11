# Legend

**Bold** means that the paper has been scheduled for LWG.

`Monospace` means that LWG is waiting on changes from the author.

~~Strikeout~~ means that LWG is done with the paper.

# LWG papers that are not waiting for a paper revision

[B1](https://github.com/cplusplus/papers/issues?q=is%3Aissue+is%3Aopen+label%3ALWG+-label%3Aneeds-revision+label%3A%22B1%3A+Focus%22), 
[B2](https://github.com/cplusplus/papers/issues?q=is%3Aissue+is%3Aopen+label%3ALWG+-label%3Aneeds-revision+label%3A%22B2%3A+Improvement%22+), 
[B3](https://github.com/cplusplus/papers/issues?q=is%3Aissue+is%3Aopen+label%3ALWG+-label%3Aneeds-revision+label%3A%22B3%3A+Addition%22)


# To be prioritized (July 2022 Polls)

## C++26
1. B2: [P2338](https://wg21.link/P2338/github) Freestanding Library: Character primitives and the C library [IS]
1. B2: [P2407](https://wg21.link/P2407/github) Freestanding Library: Partial Classes [IS]
1. B2: [P2562](https://wg21.link/P2562/github) constexpr Stable Sorting [IS]
1. B2: [P2283](https://wg21.link/P2283/github) constexpr for specialized memory algorithms [IS]
1. B3: [P2542](https://wg21.link/P2542/github) `views::concat` [IS]
1. ~~B2: [P2609](https://wg21.link/P2609/github) Relaxing Ranges Just A Smidge~~ [IS] -- Kona with SG9


# Technical reports
1. ~~B3: [P2396](https://wg21.link/P2396/github) Concurrency TS v2 Fixes~~ [Conc2TS] -- Kona
1. ~~B3: [P1478](https://wg21.link/P1478/github) Byte-wise atomic memcpy~~ [ConcTS2]  -- Kona
1. B3: [P0290](https://wg21.link/P0290/github) `apply() for synchronized_value` [ConcTS2] -- Kona (blocked, needs update/champion)
1. B3: [P0561](https://wg21.link/P0561/github) An RAII Interface for Deferred Reclamation [ConcTS2] - on hold for SG9
1. ~~B3: [P1202](https://wg21.link/P1202/github) Asymmetric Fences~~ [ConcTS2] -- Kona

1. B3: [P0814](https://wg21.link/P0814/github) hash_combine() Again [LFTS3]
1. B1: [P2161](https://wg21.link/p2161/github) Remove Default Candidate Executor [NetTS / Paper]

# Other Backlog Papers from Earlier

1. ~~B3: [P2505](https://wg21.link/P2505/github) Monadic Functions for std::expected~~ [IS]
1. ~~B3: [P2539](https://wg21.link/P2539/github) `Should the output of std::print to a terminal be synchronized with the underlying stream?` [IS]~~
1. B3: [P2551](https://wg21.link/P2551/github) Clarify intent of P1841 numeric traits [IS] (Improvement to P1841) (blocked)
1. ~~B2: [P2167](https://wg21.link/P2167/github) Improved Proposed Wording for LWG 2114 ~~[IS]
1. B2: [P2538](https://wg21.link/P2538/github) ADL-Proof projected [IS]
1. B2: [P2363](https://wg21.link/P2363/github) Extending Associative Containers With The Remaining Heterogeneous Overloads [IS]
1. B3: [P1885](https://wg21.link/P1885/github) Naming Text Encodings to Demystify Them [IS]
1. B2: [P2351](https://wg21.link/P2351/github) Mark All Library Static Cast Wrappers As nodiscard [IS]
1. B3: [P1450](https://wg21.link/P1450/github) Enriching type modification traits [IS]
1. B3: [P0493](https://wg21.link/P0493/github) `Atomic Maximum/Minimum` [IS] 
1. B3: [P0792](https://wg21.link/P0792/github) `function_ref: a non-owning reference to a Callable [IS]`
1. B2: [P1636](https://wg21.link/P1636/github) `Formatters for library types [IS]` -- stalled -- being replaced
1. B3: [P1083](https://wg21.link/P1083/github) `Move resource_adaptor from Library TS to the C++ WP [IS]` - now for 26
1. B2: [P2248](https://wg21.link/P2248/github) Enabling List-Initialization For Algorithms [IS]
1. B3: [P1901](https://wg21.link/P1901/github) Enabling the Use of weak_ptr as Keys in Unordered Associative Containers [IS]
1. B2: [P1317](https://wg21.link/P1317/github) `Remove return type deduction in std::apply [IS]` -- stalled
1. B2: [P0571](https://wg21.link/P0571/github) `Type Requirements for Algorithms [IS]`
1. B2: [P2150](https://wg21.link/P2150/github) Down with typename in the library! [IS] 
1. B3: [P0201](https://wg21.link/P0201/github) `A polymorphic value-type for C++ [IS]` - now back in LEWG
1. ~~B2: [P1264](https://wg21.link/P1264/github) Revising the wording of stream input operations [IS]~~
1. B2: [P1715](https://wg21.link/P1715/github) Loosen restrictions on "_t" typedefs and "_v" values. [IS]
1. B3: [P0549](https://wg21.link/P0549/github) `Adjuncts to std::hash [IS]` - earliest 26
1. B3: [P1841](https://wg21.link/P1841/github) `Wording for Individually Specializable Numeric Traits [IS]` (LEWG)
1. B3: [P2198](https://wg21.link/P2198/github) Freestanding Feature Test Macro Policy [IS]
1. B2: [P2013](https://wg21.link/P2013/github) Freestanding Language: Optional ::operator new [IS]  (from EWG/CWG)




# Recently culled from the prioritized list
1. ~~B2: [P2553](https://wg21.link/P2553/github) Make mdspan size_type Controllable [IS]~~ (merged in P0009)
1. ~~B2: [P2554](https://wg21.link/P2554/github) C-Array Interoperability Of mdspan [IS]~~ (merged in P0009)
1. ~~B3: [P2590](https://wg21.link/P2590/github) Explicit lifetime management [IS]~~
1. ~~B2: [P2419](https://wg21.link/P2419/github) Clarify handling of encodings in localized formatting of chrono types [IS]~~
1. ~~B2: [P2499](https://wg21.link/P2499/github) string_view Range Constructor Should Be Explicit [IS]~~
1. ~~B2: [P2165](https://wg21.link/P2165/github) Compatibility Between tuple, pair, And tuple-Like Objects [IS]~~
1. ~~B2: [P2549](https://wg21.link/P2549/github) unexpected Should Have error As Member Accessor [IS]~~
1. ~~B2: [P2540](https://wg21.link/P2540/github) Empty Product For Certain Views [IS]~~
1. ~~B3: [P0009](https://wg21.link/P0009/github) mdspan: A Non-Owning Multidimensional Array Reference [IS]~~
1. ~~B3: [P1169](https://wg21.link/P1169/github) static operator() [IS]~~
1. ~~B3: [P2374](https://wg21.link/P2374/github) views::cartesian_product  [IS]~~
1. ~~B2: [P2460](https://wg21.link/P2460/github) Relax requirements on wchar_t to match existing practices [IS]~~
1. ~~B3: [P1899](https://wg21.link/P1899/github) views::stride [IS]~~
1. ~~B2: [P2404](https://wg21.link/P2404/github) Move-Only Types For equality_comparable_with, totally_ordered_with, And three_way_comparable_with [IS]~~
1. ~~B2: [P2517](https://wg21.link/P2517/github) Add A Conditional noexcept Specification To apply [IS]~~
1. ~~B2: [P2520](https://wg21.link/P2520/github) move_iterator Should Be A Random Access Iterator [IS]~~
1. ~~B3: [P2417](https://wg21.link/P2417/github) A more constexpr bitset [IS]~~
1. ~~B2: [P2585](https://wg21.link/P2585/github) Improve default container formatting [IS] (Improvement to P2286)~~
1. ~~B3: [P2510](https://wg21.link/P2510/github) Formatting pointers [IS]~~
1. ~~B1: [P2502](https://wg21.link/P2502/github) std::generator [IS]~~
1. ~~B3: [P0429](https://wg21.link/P0429/github) A Standard flatmap [IS]~~
1. ~~B3: [P2445](https://wg21.link/P2445/github) forward_like [IS]~~
1. ~~B3: [P1223](https://wg21.link/P1223/github) find_last [IS]~~
1. ~~B3: [P1222](https://wg21.link/P1222/github) A Standard flatset [IS]~~
1. ~~B2: [P2494](https://wg21.link/P2494/github) Relaxing Range Adaptors To Allow For Move Only Types [IS]~~
1. ~~B2: [P2278](https://wg21.link/P2278/github) cbegin Should Always Return A Constant Iterator [IS]~~
1. ~~B3: [P2474](https://wg21.link/P2474/github) views::repeat [IS]~~
1. ~~B3: [P1467](https://wg21.link/P1467/github) `Extended Floating-Point Types` [IS]~~
1. ~~B2: [P2291](https://wg21.link/P2291/github) Add Constexpr Modifiers To Functions to_chars And from_chars For Integral Types In <charconv> Header  [IS]~~
1. ~~B2: [P1642](https://wg21.link/P1642/github) Freestanding \[utilities\], \[ranges\], and \[iterators\] [IS]~~
1. ~~B2: [P2408](https://wg21.link/P2408/github) Ranges Iterators As Inputs To Non-Ranges Algorithms [IS]~~
1. ~~B3: [P2322](https://wg21.link/P2322/github) ranges::fold [IS]~~
1. ~~B3: [P2302](https://wg21.link/P2302/github) ranges::contains [IS]~~
1. ~~B1: [P2465](https://wg21.link/P2465/github) Standard Library Modules std and std.all [IS]~~
1. ~~B3: [P2093](https://wg21.link/P2093/github) `Formatted output` [IS]~~
1. ~~B3: [P2446](https://wg21.link/P2446/github) views::all_move  [IS]~~
1. ~~B3: [P2467](https://wg21.link/P2467/github) Support Exclusive Mode For fstreams  [IS]~~
1. ~~B3: [P2438](https://wg21.link/P2438/github) string::substr() &&  [IS]~~
1. ~~B3: [P2508](https://wg21.link/P2508/github) Expose basic-format-string<charT, Args...> [IS]~~
1. ~~B3: [P0323](https://wg21.link/P0323/github) std::expected [IS]~~
1. ~~B2: [P1951](https://wg21.link/P1951/github) Default Arguments for pair's Forwarding Constructor [IS]~~
1. ~~B3: [P1206](https://wg21.link/P1206/github) ranges::to: A function to convert any range to a container [IS]~~
1. ~~B2: [P2251](https://wg21.link/P2251/github) Require span & basic_string_view to be Trivially Copyable [IS]~~
1. ~~B3: [P2255](https://wg21.link/P2255/github) A type trait to detect reference binding to temporary [IS]~~
1. ~~B2: [P1675](https://wg21.link/P1675/github) rethrow_exception must be allowed to copy [IS]~~
1. ~~B2: [P2387](https://wg21.link/P2387/github) Pipe support for user-defined range adaptors [IS]~~
1. ~~B3  [P2441](https://wg21.link/P2441/github) views::join_with  [IS]~~
1. ~~B2: [P2372](https://wg21.link/P2372/github) Fixing locale handling in chrono formatters [IS] **C++20**~~
1. ~~B3: [P0533](https://wg21.link/P0533/github) constexpr for &lt;cmath&gt; and &lt;cstdlib&gt; [IS]~~
1. ~~B2: [P2273](https://wg21.link/P2273/github) Making std::unique_ptr constexpr [IS]~~
1. ~~B3: [P2321](https://wg21.link/P2321/github) zip [IS]~~
1. ~~B3: [P0798](https://wg21.link/P0798/github) Monadic operations for std::optional [IS]~~
1. ~~B3: [P1328](https://wg21.link/P1328/github) Making std::type_info::operator== constexpr [IS]~~
1. ~~B3: [P1272](https://wg21.link/P1272/github) Byteswapping for fun&&nuf [IS]~~
1. ~~B2: [P1072](https://wg21.link/P1072/github) basic_string::resize_and_overwrite [IS]~~
1. ~~B2: [P0627](https://wg21.link/P0627/github) Function to mark unreachable code [IS]~~
1. ~~B3: [P0288](https://wg21.link/P0288/github) any_invocable [IS]~~
1. ~~B2: [P2077](https://wg21.link/P2077/github) Heterogeneous erasure overloads for associative containers [IS]~~
1. ~~B2: [P1147](https://wg21.link/P1147/github) Printing `volatile` Pointers [IS]~~
1. ~~B2: [P1413](https://wg21.link/P1413/github) Deprecate std::aligned_storage and std::aligned_union [IS]~~
1. ~~B3: [P2301](https://wg21.link/P2301/github) Add a pmr alias for std::stacktrace~~
1. ~~B3: [P0849](https://wg21.link/P0849/github) auto(x): DECAY_COPY in the language [IS]~~
1. ~~B3: [P1121](https://wg21.link/P1121/github) Hazard Pointers: Proposed Interface and Wording for Concurrency TS 2 [ConcTS2]~~
1. ~~B3: [P1132](https://wg21.link/P1132/github) out_ptr - a scalable output pointer abstraction [IS]~~
1. ~~B2: [P1425](https://wg21.link/P1425/github) Iterators pair constructors for stack and queue [IS]~~
1. ~~B2: [P2136](https://wg21.link/P2136/github) invoke_r [IS]~~
1. ~~B1: [P2186](https://wg21.link/P2186/github) Removing Garbage Collection Support [IS]~~
1. ~~B3: [P1122](https://wg21.link/P1122/github) Proposed Wording for Concurrent Data Structures: Read-Copy-Update (RCU) [ConcTS2]~~
1. ~~B2: [P1989](https://wg21.link/P1989/github) Range constructor for std::string_view 2: Constrain Harder [IS]~~
1. ~~B1: [P2325](https://wg21.link/P2325/github) Views should not be required to be default constructible [IS] **C++20**~~
1. ~~B2: [P2328](https://wg21.link/P2328/github) join_view should join all views of ranges [IS]~~ **C++20**
1. ~~B3: [P0881](https://wg21.link/P0881/github) A Proposal to add stacktrace library [IS]~~
1. ~~B2: [P1919](https://wg21.link/P1919/github) Expanding the Rights in SD-8 [SD-8]~~
1. ~~B2: [P0401](https://wg21.link/P0401/github) Providing size feedback in the Allocator interface [IS]~~
1. ~~B2: [P1339](https://wg21.link/P1339/github) Disallowing the friending of names in namespace std [SD-8]~~
1. ~~B3: [P1682](https://wg21.link/P1682/github) std::to_underlying [IS]~~
1. ~~B2: [P1659](https://wg21.link/P1659/github) starts_with and ends_with [IS]~~
1. ~~B2: [P2162](https://wg21.link/P2162/github) Inheriting from std::variant (resolving LWG3052) [IS]~~
1. ~~B2: [P2017](https://wg21.link/P2017/github) Conditionally safe ranges [IS]~~
1. ~~B3: [P1679](https://wg21.link/P1679/github) String Contains function [IS]~~
1. ~~B3: [P0448](https://wg21.link/P0448/github) A strstream replacement using span as buffer [IS]~~
1. ~~B1: [P2171](https://wg21.link/P2171/github) Rebasing the Networking TS on C++20 [Paper]~~
1. ~~B2: [P1518](https://wg21.link/P1518/github) Stop overconstraining allocators in container deduction guides [IS]~~
1. ~~B2: [P2160](https://wg21.link/P2160/github) Locks lock lockables (wording for LWG 2363) [IS]~~
1. ~~B2: [P2212](https://wg21.link/p2212/github) Relax Requirements for time_point::clock [IS]~~
1. ~~B3: [P1048](https://wg21.link/P1048/github) A proposal for a type trait to detect scoped enumerations [IS]~~
1. ~~B1: [P2340](https://wg21.link/P2340/github) Clarifying the status of the "C headers"~~
1. ~~B1: [P2367](https://wg21.link/P2367/github) Remove misuses of list-initialization from Clause 24 (LWG 3524) [IS]~~
1. ~~B2: [P2166](https://wg21.link/p2166/github) A Proposal to Prohibit std::basic_string and std::basic_string_view construction from nullptr [IS]~~
1. ~~B2: [P0943](https://wg21.link/P0943/github) Support C atomics in C++ [IS]~~
1. ~~B3: [P1293](https://wg21.link/P1293/github) ostream_joiner [IS]~~ paper dropped by author
1. ~~B2: [P2599](https://wg21.link/P2599/github) index_type & size_type in mdspan [IS]~~
1. ~~B2: [P2604](https://wg21.link/P2604/github) mdspan: Rename pointer and contiguous [IS]~~
1. ~~B2: [P2613](https://wg21.link/P2613/github) Add the missing empty to mdspan [IS]~~


# So high priority that LWG got to them before officially forwarded from LEWG
1. ~~B1: [P2281](https://wg21.link/P2281/github) Clarifying range adaptor objects [IS]~~
1. ~~B1: [P2216](https://wg21.link/P2216/github) std::format improvements~~
1. ~~B2: [P2231](https://wg21.link/P2231/github) Missing `constexpr` in `std::optional` and `std::variant`~~
1. ~~B2: [P1951](https://wg21.link/P1951/github) Default Arguments for pair's Forwarding Constructor~~
1. ~~B2: [P2210](https://wg21.link/P2210/github) Superior String Splitting~~

# To be prioritized from September 2021 polls
1. ~~B2: [P2418](https://wg21.link/P2418/github)   Add support for std::generator-like types to std::format [IS] **C++20**~~
1. ~~B2: [P2415](https://wg21.link/P2415/github)   What is a view? [IS] **C++20**~~
1. ~~B2: [P2432](https://wg21.link/P2432/github)   Fix istream_view  [IS] **C++20**~~

# To be prioritized from November 2021 polls
1. ~~B3: [P2442](https://wg21.link/P2442/github) Windowing range adaptors: views::chunk and views::slide [IS]~~
1. ~~B3: [P0627](https://wg21.link/P0627/github) Function to mark unreachable code [IS]~~
1. ~~B3: [P2440](https://wg21.link/P2440/github) ranges::iota, ranges::shift_left, and ranges::shift_right [IS]~~
1. ~~B3: [P2443](https://wg21.link/P2443/github) views::chunk_by [IS]~~

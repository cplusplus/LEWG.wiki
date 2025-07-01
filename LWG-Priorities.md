**NOTE: This is a "live" work document (updated with status).**

Papers were prioritized during [2024-10-22 LEWG Telecon](https://wiki.edg.com/bin/view/Wg21telecons2024/P3247#Library_Evolution_Telecon-2024-10-22) and updated for new papers by LWG group on LWG 2025-05-30 telecon.

Papers' scheduling is at LWG chairs discretion.

# Legend

**Bold** means that the paper has been scheduled for LWG.

`Monospace` means that LWG is waiting on changes from the author.

~~Strikeout~~ means that LWG is done with the paper.

# LWG papers that are not waiting for a paper revision

[B1](https://github.com/cplusplus/papers/issues?q=is%3Aissue+is%3Aopen+label%3ALWG+-label%3Aneeds-revision+label%3A%22B1%3A+Focus%22), 
[B2](https://github.com/cplusplus/papers/issues?q=is%3Aissue+is%3Aopen+label%3ALWG+-label%3Aneeds-revision+label%3A%22B2%3A+Improvement%22+), 
[B3](https://github.com/cplusplus/papers/issues?q=is%3Aissue+is%3Aopen+label%3ALWG+-label%3Aneeds-revision+label%3A%22B3%3A+Addition%22)


# To be prioritized

## C++23/C++20/DRs

## C++26
[LWG C++26 Papers](https://github.com/cplusplus/papers/issues?q=is%3Aissue%20state%3Aopen%20label%3ALWG%20-label%3Aneeds-revision%20-label%3Alwg-future-plenary%20-label%3Alwg-blocked%20sort%3Acreated-asc%20-label%3Aplenary-approved)

1. ~~B1: [P3348](https://wg21.link/P3348/github) C++26 should refer to C23 not C17~~
1. ~~B1: [P2996](https://wg21.link/P2996/github) Reflection for C++26~~
1. ~~B1: [P3284](https://wg21.link/P3284/github) write_env and unstoppable Sender Adaptors~~
1. ~~B1: [P3137](https://wg21.link/P3137/github) views::to_input~~
1. ~~B1: [P2079](https://wg21.link/P2079/github) Parallel Scheduler (Was: System Execution Context) 6/16~~
1. ~~B1: [P3149](https://wg21.link/P3149/github) async_scope -- Creating scopes for non-sequential concurrency (6/17-6/19)~~
1. ~~B1: [P3164](https://wg21.link/P3164/github) Early Diagnostics for Sender Expressions (subsumed by 3557)~~
1. B1: [P3296](https://wg21.link/P3296/github) let_async_scope 
1. ~~B1: [P3570](https://wg21.link/P3570/github): optional variants in sender/receiver (simplify interface, among other things support P3552) (6/16)~~
1. ~~B1: [P3433](https://wg21.link/P3433/github) Allocator Support for Operation States (6/16)~~
1. ~~B1: [P3293](https://wg21.link/P3293/github) Splicing a base class subobject (6/16)~~
1. ~~B1: [P3481](https://wg21.link/P3481/github) std::execution::bulk() issues (6/16)~~
1. ~~B1: [P3547](https://wg21.link/P3547/github) Modeling Access Control With Reflection~~ (reviewed by Core, leaving for LWG's final approval)
1. ~~B1: [P3557](https://wg21.link/P3557/github) High-Quality Sender Diagnostics with Constexpr Exceptions (6/16)~~
1. B1: [P3560](https://wg21.link/P3560/github) Error Handling in Reflection (need to include fix from "[P3637R0](https://wg21.link/P3637R0): Inherit std::meta::exception from std::exception") (6/16)
1. ~~B1: [P3394](https://wg21.link/P3394/github) Annotations for Reflection (1 page) (6/16)~~
1. ~~B1: [P3491](https://wg21.link/P3491/github) define_static_{string,object,array} (1 page) (6/16)~~
1. ~~B1: [P3480](https://wg21.link/P3480/github): std::simd is a range (6/17)~~
1. ~~B1: [P3096](https://wg21.link/P3096/github) Function Parameter Reflection in Reflection for C++26 (6/16)~~
1. ~~B1: [P3617](https://wg21.link/P3617/github): std::meta::reflect_constant_{array,string} (mods for P3491, should be applied directly on it)~~
1. ~~B2: [P2988](https://wg21.link/P2988/github) std::optional<T&>~~
1. ~~B2: [P2933](https://wg21.link/P2933/github) std::simd overloads for \<bit\> header~~
1. ~~B2: [P2663](https://wg21.link/P2663/github) Proposal to support interleaved complex values in std::simd~~
1. ~~B2: [P3503](https://wg21.link/P3503/github) Make type-erased allocator use in promise and packaged_task consistent~~
1. ~~B2: [P1317](https://wg21.link/P1317/github) Remove return type deduction in std::apply~~
1. ~~B2: [P2664](https://wg21.link/P2664/github) Proposal to extend std::simd with permutation API (6/17)~~
1. ~~B2: [P2876](https://wg21.link/P2876/github) Proposal to extend std::simd with more constructors and accessors (6/17)~~
1. ~~B2: [P2927](https://wg21.link/P2927/github) Observing exceptions stored in exception_ptr (6/18)~~
1. ~~B2: [P3037](https://wg21.link/P3037/github) constexpr std::shared_ptr~~
1. B2: [P3070](https://wg21.link/P3070/github) Formatting enums (6/17)
1. ~~B1: [P3552](https://wg21.link/P3552/github) Add a Coroutine Task Type (C++26 if possible)~~
1. ~~B2: [P3044](https://wg21.link/P3044/github) sub-string_view from string (6/17)~~
1. ~~B2: [P3179](https://wg21.link/P3179/github) C++ parallel range algorithms~~
1. ~~B2: [P2319](https://wg21.link/P2319/github) Prevent path presentation problems (6/17)~~
1. ~~B2: [P3383](https://wg21.link/P3383/github) mdspan.at() (6/17)~~
1. ~~B2: [P3416](https://wg21.link/P3416/github) exception_ptr_cast: Add && = delete overload (tiny) (6/18)~~
1. ~~B2: [P3503](https://wg21.link/P3503/github) Make type-erased allocator use in promise and packaged_task consistent~~
1. ~~B2: [P3008](https://wg21.link/P3008/github) Atomic floating-point min/max -- **needs re-review**~~
1. B2: [P3016](https://wg21.link/P3016/github) Resolve inconsistencies in begin/end for valarray and braced initializer lists (back from LEWG needs re-review)
1. B2: [P3567](https://wg21.link/P3567/github) flat_meow Fixes
1. ~~B3: [P3074](https://wg21.link/P3074/github) trivial unions (was std::uninitialized<T>)~~
1. B3: [P2019](https://wg21.link/P2019/github) Thread attributes (minor wording change)
1. ~~B3: [P2846](https://wg21.link/P2846/github) reserve_hint: Eagerly reserving memory for not-quite-sized lazy ranges~~
1. ~~B3: **[P2830](https://wg21.link/P2830/github) Standardized Constexpr Type Ordering** (minor wording change - 2 notes from core - Jeff to start list review)~~
1. ~~B3: [P2781](https://wg21.link/P2781/github) std::constexpr_wrapper~~
1. ~~B3: [P2786](https://wg21.link/P2786/github) Trivial Relocatability For C++26~~
1. B3: [P2758](https://wg21.link/P2758/github) Emitting messages at compile time (reviewed by Core)
***
Below the line currently

1. ~~B3: [P3111](https://wg21.link/P3111/github) Atomic Reduction Operations~~
1. ~~B2: [P3060](https://wg21.link/P3060/github) Add `std::views::upto(n)`~~
1. B2: [P0177](https://wg21.link/P0177/github) Cleaning up allocator_traits (needs revision)
1. B3: [P3516](https://wg21.link/P3516/github) Uninitialized algorithms for relocation
1. B2: [P3371](https://wg21.link/P3371/github) Fix C++26 by making the rank-1, rank-2, rank-k, and rank-2k updates consistent with the BLAS (C++26 if possible)
1. B2: [P3295](https://wg21.link/P3295/github) Freestanding constexpr containers and constexpr exception types (C++26 if possible)
1. B3: [P3319](https://wg21.link/P3319/github) Add an iota object for simd (and more) (C++26 if possible)
1. B1: [P3388](https://wg21.link/P3388/github) When Do You Know connect Doesn't Throw? (C++26 if possible)
1. B2: [P2956](https://wg21.link/P2956/github) Add saturating library support to std::simd (C++26 if possible)
1. B2: [P3690](https://wg21.link/P3690/github) Consistency fix: Make simd reductions SIMD-generic (C++26 if possible)
1. B2: [P3663](https://wg21.link/P3663/github) Future-proof `submdspan_mapping`? (C++26 if possible)
1. B1: [P3425](https://wg21.link/P3425/github) Reducing operation-state sizes for subobject child operations (pending authors)
1. B2: [P3146](https://wg21.link/P3146/github) Clarifying std::variant converting construction (wording clerification)

## C++29
1. B3: [P0260](https://wg21.link/P0260/github) C++ Concurrent Queues (C++29)
1. B3: [P3365](https://wg21.link/P3365/github) Remove deprecated `iterator` template (C++26 if possible)
1. B3: [P3366](https://wg21.link/P3366/github) Remove Deprecated Atomic Initialization API from C++26 (C++26 if possible)
1. B3: [P2873](https://wg21.link/P2873/github) Remove Deprecated locale category facets for Unicode from C++26 (C++26 if possible)
1. B2: [P3391](https://wg21.link/P3391/github) constexpr std::format
1. B3: [P3367](https://wg21.link/P3367/github) `constexpr` coroutines (Moved to C++29 due to P3590R0)
1. B3: [P3449](https://wg21.link/P3449/github) `constexpr` std::generator (Pending P3367, which moved to C++29 due to P3590R0)
1. B3: [P3125](https://wg21.link/P3125/github) constexpr pointer tagging (pending EP)


# Technical reports


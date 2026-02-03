History, status, and review outcomes can be found by visiting the GitHub Issue for the paper: `wg21.link/PNNNN/github`.

## Scheduled

<table>

<tr>
<th>Subject
<th>Bucket
<th>Minutes
<th>Chair
<th>Date & Time

<tr>

<td>

**Task Type**
<br/><a href="https://github.com/cplusplus/nbballot/issues/966">US 261-391</a>: 33.13.6.5p3, 16, 17 [task.promise] Bad specification of parameter type
<br/><a href="https://github.com/cplusplus/nbballot/issues/943">US 238-368</a>: 33.13.5 [exec.task.scheduler] Allow customizations when using task_scheduler LWG4336 (SG1 recommended rejection)
<br/><a href="https://github.com/cplusplus/nbballot/issues/960">US 254-385</a>: 33.13.6.5 [task.promise] Constraint allocator_arg argument to be the first argument LWG4334 (boarderline wording fix, see if LEWG objects)
<br/><a href="https://github.com/cplusplus/nbballot/issues/959">US 255-384</a>: 33.13.6.5 [task.promise] Use allocator from receiver's environment LWG4335 (Paper: [P3980R0](https://isocpp.org/files/papers/D3980R0.html))
<br/>**Other fixes**
<br/><a href="https://github.com/cplusplus/nbballot/issues/816">PL-007</a>: 23.7.3.7 [mdspan.sub] [mdspan.sub] Define the extent member of the strided_slice (Paper: [P3982R0](https://isocpp.org/files/papers/P3982R0.html))
<br/>**Ranges**
<br/><a href="https://github.com/cplusplus/nbballot/issues/826">DE-251</a>: 25.7.8.2 [range.filter.view] Apply P3725 Filter View Extensions for Input Ranges (DR for 23) (and duplicates: [RU-250](https://github.com/cplusplus/nbballot/issues/825), [AT9-249](https://github.com/cplusplus/nbballot/issues/824))
<br/><a href="https://github.com/cplusplus/nbballot/issues/822">US-153-247</a>: 25.7.27.1, 25.7.28.1p02.1 Remove the N>0 restriction from adjacent_transform_view
<br/><a href="https://github.com/cplusplus/nbballot/issues/842">FR-027-267</a>: 26.11.7 [uninitialized.fill] Adopt P3787R0 - Adjoints to "Enabling list-initialization for algorithms": uninitialized_fill" (Paper: [P3787R0](http://wg21.link/P3787R0))
<br/><a href="https://github.com/cplusplus/nbballot/issues/821">FR-025-246</a>: 25.7.18.2 [range.concat.view] Add a reserve_hint function to concat_view
<br/><a href="https://github.com/cplusplus/nbballot/issues/819">FR-023-244</a>: 25 [ranges] Adopt P3763 Remove redundant reserve_hint members from view classes (Paper: [P3763R1](http://wg21.link/P3763R1)) **(postponed to next week by request)**
<td>B1
<td><a href="https://docs.google.com/document/d/1t0_FgxUP6A25PdjGYewJiMB4_06tvrTjMAxU7UrljsI/edit?usp=sharing">Minutes (pending new wiki)</a>
<td>Andreas Weis
<td>2026-02-03<br>16:00 to 17:30 UTC


<tr>
<td>

**Hive (tentative, authors' constraints) / reserve_hint / constant_wrapper (Overflow)**
<br/><a href="https://github.com/cplusplus/nbballot/issues/802">CZ 1-231</a>: 23.3.8 [hive] make std::hive constexpr accepted has-paper
<br/><a href="https://github.com/cplusplus/nbballot/issues/809">US 143-238</a>: 23.3.9.3p9 [hive.capacity] Tighten specification for shrink_to_fit and reshape
<br/><a href="https://github.com/cplusplus/nbballot/issues/808">US 144-237</a>: 23.3.9.3p9 [hive.capacity] shrink_to_fit and reshape should return reallocation indication
<br/><a href="https://github.com/cplusplus/nbballot/issues/807">US 142-236</a>: 23.3.9.3p4 [hive.capacity] reserve(n) gap between postconditions and throws 
<br/><a href="https://github.com/cplusplus/nbballot/issues/913">CA-338</a>: 33.9.12.10 [exec.let] Do not extend lifetimes of input operation states for let_value, let_error, let_stopped P3373
<br/><a href="https://wg21.link/P3978R0">P3978R0</a>: constant_wrapper should unwrap on call and subscript
<br/><a href="https://github.com/cplusplus/papers/issues/2616">LWG4492</a>: std::generate and std::ranges::generate wording is unclear for parallel algorithms

<td>BX
<br/>BX
<td><a href="https://wiki.edg.com/bin/view/Wg21telecons2026/PXXXX#Library_Evolution_Telecon-2026-02-17">PXXXX Minutes</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2026/PXXXX#Library_Evolution_Telecon-2026-02-17">PXXXX Minutes</a>
<td>Fabio Fracassi
<td>2026-02-10<br>16:00 to 17:30 UTC


<tr>
<td>

**inplace_vector**
<br/><a href="https://github.com/cplusplus/nbballot/issues/813">PL-006</a>: 23.3.16.1 [inplace.vector.overview] Change the return type of inplace_vector try_push_back and try_emplace_back functions to optional
<br/><a href="https://github.com/cplusplus/nbballot/issues/799">US 150-228</a>: 23.3.16.5p8-14 [inplace.vector.modifiers] try_push_back should be revised to use const optional<&>
<br/><a href="https://github.com/cplusplus/nbballot/issues/796">GB 08-225</a>: 23.3.16 [inplace.vector] try_emplace_back and try_push_back should return optional
<br/><a href="https://github.com/cplusplus/nbballot/issues/797">US 149-226</a>: 23.3.16 [inplace.vector] Do not redesign std::inplace_vector inplace_vector
<td>B1
<td><a href="https://wiki.edg.com/bin/view/Wg21telecons2026/PXXXX#Library_Evolution_Telecon-2026-02-10">PXXXX Minutes</a>
<td>Fabio Fracassi
<td>2026-02-17<br>16:00 to 17:30 UTC

<tr>
<td><a href="https://wg21.link/PXXXXRX">PXXXXRX</a>: TBD
<br/><a href="https://wg21.link/PXXXXRX">PXXXXRX</a>: TBD
<td>BX
<br/>BX
<td><a href="https://wiki.edg.com/bin/view/Wg21telecons2026/PXXXX#Library_Evolution_Telecon-2026-02-24">PXXXX Minutes</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2026/PXXXX#Library_Evolution_Telecon-2026-02-24">PXXXX Minutes</a>
<td>Andreas Weis
<td>2026-02-24<br>16:00 to 17:30 UTC

<tr>
<td><a href="https://wg21.link/PXXXXRX">PXXXXRX</a>: TBD
<br/><a href="https://wg21.link/PXXXXRX">PXXXXRX</a>: TBD
<td>BX
<br/>BX
<td><a href="https://wiki.edg.com/bin/view/Wg21telecons2026/PXXXX#Library_Evolution_Telecon-2026-03-03">PXXXX Minutes</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2026/PXXXX#Library_Evolution_Telecon-2026-03-03">PXXXX Minutes</a>
<td>Fabio Fracassi
<td>2026-03-03<br>16:00 to 17:30 UTC

<tr>
<td>

**Last telecon before UK**
<br/><a href="https://wg21.link/P3791R0">P3791R0</a>: constexpr (deterministic) random (C++29) (tentative)
<br/><a href="https://wg21.link/PXXXXRX">PXXXXRX</a>: TBD
<td>BX
<br/>BX
<td><a href="https://wiki.edg.com/bin/view/Wg21telecons2026/PXXXX#Library_Evolution_Telecon-2026-03-10">PXXXX Minutes</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2026/PXXXX#Library_Evolution_Telecon-2026-03-10">PXXXX Minutes</a>
<td>TBD
<td>2026-03-10<br>15:00 to 16:30 UTC

</table>



## [Unscheduled](https://github.com/cplusplus/papers/issues?q=is%3Aissue+is%3Aopen+label%3ALEWG+-label%3Aneeds-revision+label%3Aready-for-library-evolution-meeting-review+-label%3Ascheduled-for-library-evolution+-label%3Alibrary-evolution-deferred)

<table>

<tr>
<th>Subject
<th>Bucket
<th>Minutes
<th>Chair
<th>Date & Time
 
<tr>
<td>*<a href="https://wg21.link/P3059R1">P3059R1</a>: Making user-defined constructors of view iterators/sentinels private (fix)*
<br/><a href="https://wg21.link/P3364R0">P3364R0</a>: Remove deprecated function u8path (pending SG16)
<br/><a href="https://wg21.link/P0178R0">P0178R0</a>: Allocators and swap
<br/><a href="https://wg21.link/P2929R0">P2929R0</a>: simd_invoke
<br/><a href="https://wg21.link/P2769R3">P2769R3</a>: get_element customization point object (pending revision)
<br/><a href="https://wg21.link/P2964R0">P2964R0</a>: Allowing user-defined types in std::simd
<br/><a href="https://wg21.link/P2527R3">P2527R3</a>: std::variant_alternative_index and std::tuple_element_index
<br/><a href="https://wg21.link/P2956R0">P2956R0</a>: Add saturating library support to std::simd
<br/><a href="https://wg21.link/P3234R0">P3234R0</a>: Utility to check if a pointer is in a given range (related to core discussion)
<br/><a href="https://wg21.link/P1315R7">P1315R7</a>: secure_clear / memset_explicit (waiting for resolution in LWG/Core)
<br/><a href="https://wg21.link/P2964R0">P1708R8</a>: Basic Statistics
<br/><a href="https://wg21.link/P3094R5">P3094R5<a/>: std::basic_fixed_string
<br/><a href="https://wg21.link/P3234R1">P3234R1</a>: Utility to check if a pointer is in a given range (core issues)
<br/><a href="https://wg21.link/P2959R0">P2959R0</a>: Container Relocation
<br/><a href="https://wg21.link/P2967R0">P2967R0</a>: Relocation Is A Library Interface
<br/><a href="https://wg21.link/P1144R10">P1144R10</a>: std::is_trivially_relocatable
<br/><a href="https://wg21.link/P3055R1">P3055R1</a>: Relax wording to permit relocation optimizations in the STL
<br/><a href="https://wg21.link/P2047R7">P2047R7</a>: An allocator-aware optional type
<br/><a href="https://wg21.link/P3153R0">P3153R0</a>: An allocator-aware variant type
<br/><a href="https://wg21.link/P2781R4">P3135R0</a>: Hazard Pointer Extensions
<br/><a href="https://wg21.link/P3047R0">P3047R0</a>: Remove deprecated namespace `relops` from C++26

<td>B2
<br/>B2
<br/>B2
<br/>B2
<br/>B2
<br/>B2
<br/>B3
<br/>B3
<br/>B3
<br/>B2
<br/>B3
<br/>B3
<br/>B3
<br/>B3
<br/>B3
<br/>B3
<br/>B2
<br/>B3
<br/>B3
<br/>B3 (C++29)
<br/>B2 (C++29)

<td><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P3059#Library_Evolution_Telecon-2025-01-21">P3059</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P3364#Library_Evolution_Telecon-2025-01-21">P3364</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P0178#Library-Evolution-2025-01-01">P0178</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P2929#Library-Evolution-2025-01-01">P2929</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P2769#Library-Evolution-2025-01-01">P2769</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P2964#Library-Evolution-2025-01-01">P2964</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P2527#Library-Evolution-2025-01-01">P2527</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P2956#Library-Evolution-2025-01-01">P2956</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P3234#Library-Evolution-2025-01-01">P3234</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P1315#Library_Evolution_2025-01-01">P1315</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P1708#Library-Evolution-2025-01-01">P1708</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P3094#Library-Evolution-2025-01-01">P3094</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P3234#Library-Evolution-2025-01-01">P3234</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P2959#Library-Evolution-2025-01-01">P2959</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P2967#Library-Evolution-2025-01-01">P2967</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P1144#Library-Evolution-2025-01-01">P1144</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P3055#Library-Evolution-2025-01-01">P3055</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P2047#Library-Evolution-2025-01-01">P2047</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P3153#Library-Evolution-2025-01-01">P3153</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P3135#Library-Evolution-2025-01-01">P3135</a>
<br/><a href="https://wiki.edg.com/bin/view/Wg21telecons2025/P3047#Library_Evolution_Telecon-2025-01-28">P3047</a>


<td>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD
<br/>TBD

<td>2026-XX-XX<br>15:00 to 16:30 UTC

</table>


## Past

<table>

<tr>
<th>Subject
<th>Bucket
<th>Minutes
<th>Chair
<th>Date & Time

<tr>
<td>

**First 2026 telecon!**
<br/><a href="https://isocpp.org/files/papers/P3826R3.html">P3826R3</a>: Fix or Remove Sender Algorithm Customization
<br/>(Discuss: <a href="https://wiki.edg.com/bin/view/Wg21kona2025/US207">US-207</a>, FI-331, CA-358, FR-031, US 202)
<td>B1
<td><a href="https://docs.google.com/document/d/1t0_FgxUP6A25PdjGYewJiMB4_06tvrTjMAxU7UrljsI/edit?usp=sharing">Minutes (pending new wiki)</a>
<td>Andreas Weis
<td>2026-01-06<br>16:00 to 17:30 UTC

<tr>
<td>

**Reflection**
<br/><a href="https://github.com/cplusplus/nbballot/issues/667">US 49-090</a>: 13.2 [temp.param] Add "is_structural_type" query facility to the library P3856
<br/><a href="https://github.com/cplusplus/nbballot/issues/724">US 82-145</a>: [meta.const.eval] Extend std::is_within_lifetime (Adopt P3450)
<br/><a href="https://github.com/cplusplus/nbballot/issues/739">FR-013-159</a>: 21.4.1 [meta.syn] Facilitate the implementations of meta::members_of
<br/><a href="https://github.com/cplusplus/nbballot/issues/752">AT 5-183 </a>: 21.4.15p11 [meta.reflection.array] Consistently use std::array return type for reflect_constant_array
<br/><a href="https://github.com/cplusplus/nbballot/issues/766">US 90-197</a>: 21.4.3p4-5 [meta.define.static] Return reference (not pointer) from define_static_object P3739
<td>B1
<td><a href="https://docs.google.com/document/d/1t0_FgxUP6A25PdjGYewJiMB4_06tvrTjMAxU7UrljsI/edit?usp=sharing">Minutes (pending new wiki)</a>
<td>Fabio Fracassi
<td>2026-01-13<br>16:00 to 17:30 UTC


<tr>
<td>

**Reflection Overflow**
<br/><a href="https://github.com/cplusplus/nbballot/issues/769">US 93-200</a>: 21.4.6 [meta.reflection.names] Add has_source_location query
<br/><a href="https://github.com/cplusplus/nbballot/issues/773">US 98-204</a>: 21.4.7p26 [meta.reflection.queries] Replace is_complete_type with throwing assert_is_complete
<br/><a href="https://github.com/cplusplus/nbballot/issues/740">FR-014-160</a>: 21.4.1 [meta.syn] string_view, span, string, and vector should be structural types
<td>B1
<td><a href="https://docs.google.com/document/d/1t0_FgxUP6A25PdjGYewJiMB4_06tvrTjMAxU7UrljsI/edit?usp=sharing">Minutes (pending new wiki)</a>
<td>Fabio Fracassi
<td>2026-01-20<br>16:00 to 17:30 UTC
<tr>
<td>

**(non) constexpr uncaught_exceptions and current_exception / Trivially copyable / std::atomic_ref::address**
<br/><a href="https://github.com/cplusplus/nbballot/issues/697">US 67-118</a>: 17.9.2, 17.9.6 [support.exception] Do not make uncaught_exceptions() and current_exception() constexpr (and duplicates: [PL-012](https://github.com/cplusplus/nbballot/issues/696),[GB 03-119](https://github.com/cplusplus/nbballot/issues/698), [DE-120](https://github.com/cplusplus/nbballot/issues/699), [FI-121](https://github.com/cplusplus/nbballot/issues/700)) (Paper "[P3842R0](https://isocpp.org/files/papers/P3842R0.html): A conservative fix for constexpr uncaught_exceptions() and current_exception()" express intent).
<br/><a href="https://github.com/cplusplus/nbballot/issues/786">US 135-216</a>: 22.8.6.4p2, 5 [expected.object.assign] expected should be trivially copyable as appropriate
<br/><a href="https://github.com/cplusplus/nbballot/issues/787">US 136-217</a>: 22.8.7.4p1, 4 [expected.void.assign] expected<void, E> should be trivially copyable as appropriate
<br/><a href="https://wg21.link/p3960">P3960R0</a>: Define copy-constructibility-from-bytes (alternative approach)
<br/><a href="https://github.com/cplusplus/nbballot/issues/780">US 132-211</a>: 22.3.2p20, 23, 32, 36 [pairs.pair] pair should be trivially copyable as appropriate
<br/><a href="https://github.com/cplusplus/nbballot/issues/781">US 133-212</a>: 22.4.4.3p2, 5, 8, 12 [tuple.assign] tuple should be trivially copyable as appropriate
<br/><a href="https://github.com/cplusplus/nbballot/issues/885">FR-030-310</a>: 32.5.7.2 [atomics.ref.ops] std::atomic_ref::address should return uintptr_t ([P3936](https://wg21.link/p3936))
<td>B1
<td><a href="https://docs.google.com/document/d/1t0_FgxUP6A25PdjGYewJiMB4_06tvrTjMAxU7UrljsI/edit?usp=sharing">Minutes (pending new wiki)</a>
<td>Andreas Weis
<td>2026-01-27<br>16:00 to 17:30 UTC


<tr>

</table>
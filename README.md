<p align="center">
  <img src="banner-linux.svg" alt="C++ · macOS · Windows · Linux" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white" alt="macOS">
  <img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-AC162C?style=for-the-badge&logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code">
</p>

<p align="center">I fix bugs, add regression tests and test other contributors' pull requests<br>on Windows (RTX 2060), macOS (Apple M4) and Linux (WSL2).</p>

<p align="center">
  <a href="https://github.com/boykopovar/AnyPS5"><img src="card-anyps5.svg" alt="AnyPS5: 29 merged, 1 in review, 20 reports" width="48%"></a>
  <a href="https://github.com/ggml-org/llama.cpp"><img src="card-llamacpp.svg" alt="llama.cpp: 2 merged, 2 in review, 3 reviews" width="48%"></a>
</p>

### Highlights

- **PS5SX2** (PCSX2 port) boots its PS2 BIOS to the language screen on Windows, with #27327 and #27140 · [#26600](https://github.com/boykopovar/AnyPS5/pull/26600), [#26653](https://github.com/boykopovar/AnyPS5/pull/26653)
- **ProsperoCraft** (Minecraft Java launcher): its Java runtime starts and its downloads finish on Windows · [#27330](https://github.com/boykopovar/AnyPS5/pull/27330)
- **osu!** no longer closes after 2 s on macOS; with #17611 a map plays at 55-60 FPS · [#24792](https://github.com/boykopovar/AnyPS5/pull/24792)
- **llama.cpp**: Vulkan `ROUND` now gives the same result as the CPU · [#33528](https://github.com/ggml-org/llama.cpp/pull/33528) (merged)

### Details

#### AnyPS5

<details>
<summary>🏆 <b>More results</b> (11)</summary>

| | Result |
|---|---|
| 🎮 | Syobon Action from 7.5 to 29.5 FPS under Rosetta ([#21766](https://github.com/boykopovar/AnyPS5/pull/21766), merged) |
| 🎮 | Half-Life (XashPS5) reaches its first map on macOS (with #17611) and on Windows at 60 FPS ([#25658](https://github.com/boykopovar/AnyPS5/pull/25658), merged) |
| 🎮 | Savage Wind (Breath of the Wild port) no longer crashes at startup on macOS ([#25091](https://github.com/boykopovar/AnyPS5/pull/25091), merged) |
| 🔍 | SuperTuxKart on Windows: found what triggers the 0.4 s stalls of the opt-in label traps in #30944 and sent a patch, merged with it: 5–7 stalls per 10 s became 0–1 ([comment](https://github.com/boykopovar/AnyPS5/pull/30944#issuecomment-7996085341)) |
| 🔍 | PSFlyCast: found the cause of the black boxes left with #32393 and sent a fix for it, with a test ([comment](https://github.com/boykopovar/AnyPS5/pull/32393#issuecomment-8014738069)) |
| 🔍 | GBCXY (Game Boy emulator) freeze traced to the known use-after-free of #8648: a third title, and it hangs instead of stopping ([comment](https://github.com/boykopovar/AnyPS5/issues/8648#issuecomment-7230452401)) |
| 🔍 | PS5SX2 frame time measured: 38 GPU round trips per frame, and a fast/slow start mode ([#25912](https://github.com/boykopovar/AnyPS5/issues/25912#issuecomment-7216827537)) |
| 🔍 | Afterglow on NVIDIA: found the change that broke `APS5_ASYNC_PIPELINE_WORDS` ([#26186](https://github.com/boykopovar/AnyPS5/issues/26186)) |
| 🧪 | `guest_net_ctl` abort reproduced on Windows; the fix cites the numbers ([#27408](https://github.com/boykopovar/AnyPS5/issues/27408)) |
| 🧪 | First Linux run of [#25589](https://github.com/boykopovar/AnyPS5/pull/25589#pullrequestreview-6081352719): DOOM converts twice with the fix |
| 🧪 | 8 mesh-shader titles start on macOS with #17611 ([review](https://github.com/boykopovar/AnyPS5/pull/17611#pullrequestreview-6006646487)); Clone Hero: Encore, first report, ~120 FPS ([report](https://github.com/boykopovar/AnyPS5/discussions/23570)) |

</details>

<details>
<summary>🔄 <b>Pull requests in review</b> (1)</summary>

| | Pull request | What it does |
|---|---|---|
| 👍 | [#25017](https://github.com/boykopovar/AnyPS5/pull/25017) | libkernel: `SOCK_SEQPACKET` socketpairs on macOS (Parallax Browser gets past its socket probe) |

👍 approved · 🟡 in review · 🔧 changes made, waiting for re-review

</details>

<details>
<summary>✅ <b>Merged pull requests</b> (29)</summary>

| | Pull request | What it does |
|---|---|---|
| ✅ | [#32409](https://github.com/boykopovar/AnyPS5/pull/32409) | AGC: the first write of a tiled image from 1 to 64 MiB reaches guest memory before its label (Homebrew Mania read black pixels at start-up and stopped; with this and #31890 it reaches its menu) |
| ✅ | [#28752](https://github.com/boykopovar/AnyPS5/pull/28752) | Windows: the last four host shared mutexes (pthread semaphore registry, AGC map import gate, user service callbacks, rejected texture cache) are primed, so a concurrent first lock still excludes |
| ✅ | [#30213](https://github.com/boykopovar/AnyPS5/pull/30213) | Tools: `audit_dump` skips helper ELFs that a title opens as files, not modules (Second Coat and Prospero Disk stopped the whole audit) |
| ✅ | [#27330](https://github.com/boykopovar/AnyPS5/pull/27330) | libc: Windows memory hints in the system reserved range are placed at the hint (ProsperoCraft's JVM starts) |
| ✅ | [#24311](https://github.com/boykopovar/AnyPS5/pull/24311) | `guest_math`: read only the standard exception flags (failed on every macOS run) |
| ✅ | [#27801](https://github.com/boykopovar/AnyPS5/pull/27801) | libkernel: `sceKernelRaiseException` waits while the target thread blocks the signal (tested on Windows, Linux and macOS) |
| ✅ | [#28369](https://github.com/boykopovar/AnyPS5/pull/28369) | libkernel: timed waits keep `errno` on macOS (`guest_event_flag_wake` aborted on every run) |
| ✅ | [#28511](https://github.com/boykopovar/AnyPS5/pull/28511) | AGC tests: the null image tests no longer fail on GPUs without null descriptors (MoltenVK), where the image size query reads the 1×1 placeholder |
| ✅ | [#28393](https://github.com/boykopovar/AnyPS5/pull/28393) | AGC tests: the border colour register test skips instead of aborting on GPUs without custom border colours (MoltenVK) |
| ✅ | [#28373](https://github.com/boykopovar/AnyPS5/pull/28373) | Tests: the `bad_alloc` check keeps its oversized allocation under clang (`guest_libstdcxx_dll_throws_badalloc` failed on every run on macOS) |
| ✅ | [#24967](https://github.com/boykopovar/AnyPS5/pull/24967) | Relinker: macOS loads games at 0x400000 (Ruffle Flash no longer crashes) |
| ✅ | [#26593](https://github.com/boykopovar/AnyPS5/pull/26593) | Shader: an image a shader stores to is read back through its storage binding |
| ✅ | [#22572](https://github.com/boykopovar/AnyPS5/pull/22572) | AGC: reject command-buffer jump loops at once (`agc_driver` 24–194 s → 12 s) |
| ✅ | [#26600](https://github.com/boykopovar/AnyPS5/pull/26600) | AGC: NGG vertex programs draw line lists (PS5SX2's PS2 menu) |
| ✅ | [#25091](https://github.com/boykopovar/AnyPS5/pull/25091) | libc: macOS memory hints in the sealed range go to the top of the arena (Savage Wind starts) |
| ✅ | [#24201](https://github.com/boykopovar/AnyPS5/pull/24201) | Shader: a barrier before a scratch pool slot is released on MoltenVK (`agc_driver_scratch_pool` failed 17 of 20 runs on the M4; 50 of 50 pass) |
| ✅ | [#26653](https://github.com/boykopovar/AnyPS5/pull/26653) | libkernel: `SA_SIGINFO` handlers run for `SIGSEGV` and `SIGBUS` faults (PS5SX2's fastmem crashed 3 of 3 times as its PS2 system menu started; ran 8 min without an error; ProsperoCraft's Java runtime stopped in 5 of 5 downloads, now downloads all 576 MB); [merged with `main` after #27140](https://github.com/boykopovar/AnyPS5/pull/26653#issuecomment-7203255577); [review fixes](https://github.com/boykopovar/AnyPS5/pull/26653#issuecomment-7205520027): `si_code` matches between Windows and Linux (also for no-access pages) and the handler gets the thread's signal mask, tested on both (200 of 200 runs each; the new tests fail without the fixes); approved |
| ✅ | [#25658](https://github.com/boykopovar/AnyPS5/pull/25658) | Shader: link user-data tails through copied pointers, branching bodies and geometry fronts (XashPS5 stopped at three shader tails; Half-Life now draws its first map). |
| ✅ | [#25031](https://github.com/boykopovar/AnyPS5/pull/25031) | Relinker: macOS loads `.sprx` dependencies and `libkernel_sys` (Kodi stopped before starting; now runs its own code) |
| ✅ | [#25093](https://github.com/boykopovar/AnyPS5/pull/25093) | libwebrtc: `main` builds again with Apple clang (a `const` cast in `RtpPacketReceived` stopped the macOS build) |
| ✅ | [#24792](https://github.com/boykopovar/AnyPS5/pull/24792) | Relinker: a macOS game can `mprotect` its own image (osu! closed 2 s after launch on macOS) |
| ✅ | [#21972](https://github.com/boykopovar/AnyPS5/pull/21972) | AGC: fewer label stores on macOS (SuperTuxKart frame time 147 → 132 ms) |
| ✅ | [#21766](https://github.com/boykopovar/AnyPS5/pull/21766) | Relinker: Syobon Action from 7.5 to 29.5 FPS under Rosetta |
| ✅ | [#22859](https://github.com/boykopovar/AnyPS5/pull/22859) | NKWebKit: fix a test that crashed on macOS (clang called the test's own constructor instead of the export) |
| ✅ | [#22313](https://github.com/boykopovar/AnyPS5/pull/22313) | `select` test waits for the loopback datagram (failed 19 of 20 runs on macOS) |
| ✅ | [#21767](https://github.com/boykopovar/AnyPS5/pull/21767) | LibreSSL3: missing `<initializer_list>` |
| ✅ | [#21525](https://github.com/boykopovar/AnyPS5/pull/21525) | LibreSSL builds on macOS |
| ✅ | [#24223](https://github.com/boykopovar/AnyPS5/pull/24223) | libcurl: a real `socketpair` for multi wakeups on macOS (`guest_curl_sockets` failed 19 of 20 runs; 50 of 50 pass) |
| ✅ | [#24320](https://github.com/boykopovar/AnyPS5/pull/24320) | libc: `floorl`, `ceill` and `truncl` raise inexact when they round on macOS, as the console does |

</details>

<details>
<summary>🐞 <b>Bug reports</b> (7)</summary>

| Issue | Found |
|---|---|
| [#27336](https://github.com/boykopovar/AnyPS5/issues/27336) | Windows: once an elevated process creates `%TEMP%\AnyPS5`, unelevated runs that use named shared memory abort with "Access is denied" until the directory is removed by hand. Closed, resolved by [#27394](https://github.com/boykopovar/AnyPS5/pull/27394), which passed the report's steps here ([review](https://github.com/boykopovar/AnyPS5/pull/27394#pullrequestreview-6074746504)) |
| [#26186](https://github.com/boykopovar/AnyPS5/issues/26186) | Since #25434, `APS5_ASYNC_PIPELINE_WORDS` no longer defers a slow first-visit pipeline, so Afterglow exits again on NVIDIA (4 of 4 runs; 3 of 3 run with #25434 reverted); the maintainer's fix, [#26196](https://github.com/boykopovar/AnyPS5/pull/26196), keeps it running |
| [#23708](https://github.com/boykopovar/AnyPS5/issues/23708) | `agc_storage_write_back_host_retile` failed 3 runs in 4 on Windows / RTX 2060; bisected to the pull request that added it. The cause is a race in the test; the fix, [#23751](https://github.com/boykopovar/AnyPS5/pull/23751), passes on five other NVIDIA cards and is merged (closed, resolved) |
| [#24728](https://github.com/boykopovar/AnyPS5/issues/24728) | SuperTuxKart at ~10 FPS on macOS: one GPU round trip per draw, and Rosetta's cost of re-protecting watched memory (~0.2 ms per MiB); a 1 MiB fault-ahead block gains ~3–8 % |
| [#22565](https://github.com/boykopovar/AnyPS5/issues/22565) | `agc_driver` took up to 123 s on Windows because its self-linking buffer check ran to the timeout; the fix, [#22572](https://github.com/boykopovar/AnyPS5/pull/22572), is merged (closed, resolved) |
| [#22270](https://github.com/boykopovar/AnyPS5/issues/22270) | macOS: guest paths near `PATH_MAX` fail with `ENAMETOOLONG` because the host prefix makes them longer. Closed, resolved by [#22932](https://github.com/boykopovar/AnyPS5/pull/22932), which passed the two failing tests here ([review](https://github.com/boykopovar/AnyPS5/pull/22932#pullrequestreview-5958183891)) |
| [#22317](https://github.com/boykopovar/AnyPS5/issues/22317) | macOS: `sceNetConnect` with a timeout to a bound, non-listening loopback port returned `EAGAIN` (closed, resolved) |

</details>

<details>
<summary>🎮 <b>Game reports</b> (13)</summary>

| Game | Result |
|---|---|
| [PS5SX2](https://github.com/boykopovar/AnyPS5/pull/27140#pullrequestreview-6072198106) | Its PS2 system menu stops at four points on Windows: PCSX2's fastmem faults (#26653), a SIGPROF from its own profiler (#27140), a `v_interp_mov` P10 read (#1413, fixed by #27327) and NGG line lists (#26600). With the four, and no local workaround, it reaches its language screen at ~10 FPS; without #26600 or #27140 it stops 2 of 2 times. [Where the frame goes](https://github.com/boykopovar/AnyPS5/issues/25912#issuecomment-7198082557): 38 GPU round trips per frame |
| PS5 OpenGL Showcase ([RTX 2060](https://github.com/boykopovar/AnyPS5/issues/28306#issuecomment-7340675892), [Nsight](https://github.com/boykopovar/AnyPS5/issues/28306#issuecomment-7341214748)) | Slow particle dispatch on NVIDIA (#28306): the RTX 2060 (Turing) takes 17–21 ms on it, like the newer RTX 5060 Ti and 5070. A Nsight GPU Trace shows why: the dispatch reads and writes system memory over PCIe, and its warps sit waiting (79 % of warp slots, 0.13 % instruction issue). Closed as fixed by #16831 |
| [SmartTube](https://github.com/boykopovar/AnyPS5/discussions/17046#discussioncomment-20075554) | Windows / RTX 2060: builds its home feed and reaches its Sign in page with the QR and device code at 60 FPS on `main` since 2026-12-01 (it used to stay on "Loading code...") |
| [15 mesh-shader titles](https://github.com/boykopovar/AnyPS5/pull/17611#pullrequestreview-6006646487) | With #17611 on macOS, 8 that stopped on `main` now start (SpeedBreaker, PSXS5, SwanStation, DevilutionX, PSFlyCast, OGBox, Mario 64, FBNeo); the four N64 recompilations ask for 8x MSAA, which the Mac does not offer |
| [Crux2](https://github.com/boykopovar/AnyPS5/discussions/18182#discussioncomment-19796785) | First macOS report: needs `ROSETTA_ADVERTISE_AVX=1` to pass its AVX2 check, then stops at its first present on mesh shaders (#17611) |
| Afterglow ([macOS](https://github.com/boykopovar/AnyPS5/discussions/13019#discussioncomment-19797074), [Windows](https://github.com/boykopovar/AnyPS5/discussions/13019#discussioncomment-19730524), [cause on NVIDIA](https://github.com/boykopovar/AnyPS5/discussions/13019#discussioncomment-19830592)) | macOS: the Metal compiler runs out of memory on a 30 MB MSL shader; `APS5_FAST_F32=1` shrinks it to 7–9 MB and it compiles, but the title still exits before its first frame. Windows / RTX 2060: the NVIDIA driver takes ~40 s to compile the pipeline of its large pixel shader, while the title gives up after 2 s, so the compile never finishes or gets cached; once it has been compiled, the title starts at 60 FPS |
| [osu! ProjectCadence](https://github.com/boykopovar/AnyPS5/discussions/17969#discussioncomment-19788361) | First macOS report: closed after 2 s; fixed the cause in #24792 (merged), and with #17611 a map plays at 55–60 FPS on the M4 |
| vkQuake ([NVIDIA](https://github.com/boykopovar/AnyPS5/pull/21708#pullrequestreview-5956522777), [macOS](https://github.com/boykopovar/AnyPS5/pull/17611#pullrequestreview-6002155105)) | Black screen on NVIDIA, fixed by #21708 (merged). On macOS it plays at ~44 FPS with #17611; ccleste and PSteroid5 still need barycentrics (#9387) |
| [Clone Hero: Encore](https://github.com/boykopovar/AnyPS5/discussions/23570) | First report in AnyPS5: menu, song list and a song at ~120 FPS on Windows / RTX 2060, audio checked against the song's stems |
| [SudokuZen](https://github.com/boykopovar/AnyPS5/discussions/12236#discussioncomment-19745687) | Quits at its first draw whenever NVIDIA's driver shader cache is empty (4/4 runs; 5/5 fine with a warm cache): the #4399 shader still hits ps5-opengl's 2 s wait on `main` |
| [Brogue CE](https://github.com/boykopovar/AnyPS5/discussions/23592), [Dungeon Crawl](https://github.com/boykopovar/AnyPS5/discussions/23591), [NetHack](https://github.com/boykopovar/AnyPS5/discussions/23590), [ClanBomber](https://github.com/boykopovar/AnyPS5/discussions/23589), [Towelket](https://github.com/boykopovar/AnyPS5/discussions/23593) | First reports in AnyPS5, all playable on Windows / RTX 2060; Brogue, Dungeon Crawl and Towelket also on macOS. Towelket's itch.io download fails in the game itself |
| [SuperTuxKart](https://github.com/boykopovar/AnyPS5/discussions/17047#discussioncomment-19662997) | Was drawn purple on macOS and Windows / NVIDIA after #16053; fixed on `main` by #20827: the menu draws correctly on macOS at 44 FPS |
| [Syobon Action](https://github.com/boykopovar/AnyPS5/discussions/5932#discussioncomment-19661388) | Slow on macOS; cause found and fixed in #21766 (7.5 → 29.5 FPS) |

</details>

#### llama.cpp

<details>
<summary>🔄 <b>Pull requests in review</b> (2)</summary>

| | Pull request | What it does |
|---|---|---|
| 🟡 | [#34001](https://github.com/ggml-org/llama.cpp/pull/34001) | WebGPU: `ROUND` matches `roundf` for 0.49999997 and odd integers in [2^23, 2^24), and the exact-compare test from #33528 comes back (fails on `master`, passes with the fix on an RTX 2060) |
| 🟡 | [#34103](https://github.com/ggml-org/llama.cpp/pull/34103) | Sampling: backend top-p and min-p keep `min_keep` tokens, and min-p = 1 keeps the top token instead of none, as on the CPU (#32141; the new test fails on `master` and passes with the fix on CPU and an RTX 2060) |

🟡 in review

</details>

<details>
<summary>✅ <b>Merged pull requests</b> (2)</summary>

| | Pull request | What it does |
|---|---|---|
| ✅ | [#34005](https://github.com/ggml-org/llama.cpp/pull/34005) | WebGPU: `CUMSUM` follows row strides and indexes rows past 65535, so the non-contiguous cases from #33576 and a new 90000-row test pass (fail on `master`, pass with the fix on an RTX 2060) |
| ✅ | [#33528](https://github.com/ggml-org/llama.cpp/pull/33528) | Vulkan: `ROUND` matches `roundf` for 0.49999997 and odd integers in [2^23, 2^24) |

</details>

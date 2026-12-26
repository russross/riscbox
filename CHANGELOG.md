Riscbox changelog
=================

Unreleased
----------

*   Update flate2 to 1.1.11 and crc32fast to 1.5.6. Use bundler module resolution for TypeScript 7.1.2.

*   Deploy the demo's hash-named runtime beside its app, with the image
    configuration and split drive under `images/`; Pages keeps only current assets.

*   Generate optional Brotli quality 11 siblings for split disk blocks, keeping
    the original blocks and warning when the Brotli executable is unavailable.

*   Cache WASM in a hash-named path with `force-cache`; continue revalidating
    configuration and WASM without a content-hash path.

*   Update the Linux LTS kernel to 6.18.71 and U-Boot to 2026.10, fetching
    U-Boot from its new upstream release host. Allow U-Boot to relocate the
    device tree to satisfy its updated memory reservation checks.

*   Package client assets as Brotli files in one content-hashed directory,
    with stable individual names and root-level network documentation and types.

*   Bound benchmark and demo image-builder QEMU termination with a five-second
    forced-kill fallback, detach console input from the terminal, and exit on
    interrupted preparation before cleaning temporary files.

*   Create the demo's ext4 volume without a journal.

*   Measure Rust `-Os` versus `-O3` with C fixed at `-O3` using six browser
    samples per workload. Find no repeatable performance gain across the
    loop, SQLite, and TinyCC workloads, while `-O3` increases WASM size by
    30.0% raw and 20.6% gzipped. Retain the Rust `-Os` default and record
    the comparison in the benchmark guide.

*   Add a manual Chrome/WASM benchmark image with a checked integer loop,
    in-memory SQLite, and serial TinyCC builds of the five BSD games on ext4.
    Warm immutable disk chunks in the browser cache while preserving normal
    Rust HTTP-cache eviction and disk overlays; fail on transport cache misses.
    Save fixed-workload timings, correctness output, disk fetch counts, exact
    runtime/fixture fingerprints, and optional per-workload CPU profiles.
    Compare independently saved runtime results. Keep benchmarks outside all
    routine builds, tests, releases, acceptance checks, and GitHub workflows.

*   Trim demo examples to Adventure, ATC, Robots, Snake, and Spirhunt. Load
    Robots by default and remove Hangman's dictionary package and image data.

*   Split the demo image into 256 KiB chunks and prefetch into the browser cache
    with two concurrent transfers.
    Start with the terminal unfocused, pause new prefetch requests during terminal
    focus, and resume on blur while allowing in-flight transfers to finish.

*   Show demo speed averages and clock/CPU uptime in the VM status legend,
    refreshing once per second while running and freezing at halt. Gray out
    empty/binary editor selections, remove VM pulses, and replace source trees
    immediately with pulses on their new entries.

*   Add `speed()` with 1/5/15-second active-time Mcycles/s averages and clock
    and cycling uptime in seconds. Rust retains whole quantum samples with
    rolling totals. Measurements reset on every boot and freeze at halt.

*   Wait for fresh shell output after demo game exits so Chrome acceptance
    cannot send the next command to a game still shutting down. Disable uv's
    dependency cache in Release and Demo because standalone scripts have no
    package dependencies or dependency manifests.

*   Simplify the demo into draggable file/editor/terminal panes with a compact
    lifecycle legend and collapsed details. Replace Wterm with container-fitted
    xterm.js using risclet's terminal setup. Source selection replaces live 9p
    content; selection opens files immediately, editor blur or idle saves them,
    and external changes replace buffered edits. Pulse affected files and panes.
*   Use an 80 MiB writable ext4 demo image without tmpfs overlays. Rename the
    share to `/shared` and the login user to `riscbox`, use Alpine's shell prompt,
    and omit nano and standalone less. Reboot retains home and temporary files;
    image reset discards disk changes while preserving the share.

*   Split GitHub automation into Release and Demo workflows. Every main push
    checks the current version tag first; untagged versions pass core checks
    and packaging before tag creation and publication. Failed builds retry on
    a later push. Publication calls Demo, which also runs manually against the
    published workspace version. Check deployment freshness and serialize
    automatic and manual Pages deployments together.

2026.10.5 — 2026-10-05
----------------------

*   Add manual `demo` mode to the Release workflow to rebuild and redeploy
    current demo sources against an already-published runtime archive. Default
    to the latest release, with an optional explicit tag. Run Chrome acceptance
    before Pages deployment without building or publishing a new core release.

*   Consolidate browser VM creation into `Riscbox.prepare(options)`, returning a
    halted VM with all block devices ready. Accept configuration URLs, text, or
    objects, per-slot block source overrides, callbacks, and preparation
    cancellation in one call. Fetch WASM automatically with streaming
    instantiation; revalidate cached WASM and configuration. Remove the separate
    instantiation, configuration-loading, preparation, and startup APIs.
    Destroyed clients enter terminal `destroyed` state and cannot be reused.

*   Halt powers off all guest device interfaces and retires guest interactions
    while retaining RAM and backing stores. Filesystem `clear()` recursively
    unlinks content with ordinary inode/fid lifetimes; halted filesystem `reset()`
    replaces the namespace. HTTP disk `reset()` discards write overlays and
    retains clean cache; array disks reject it.

*   Size demo panels from their widgets so explanatory text does not force the
    file tree and editor below the console before the widgets run out of room.

*   Replace the demo's three small BSD examples with all 18 vendored,
    self-contained BSD-GAMES 3.3 TinyCC projects. Add ncurses development files,
    terminal data, and Hangman's dictionary to Alpine. Build every game during
    image preparation and check compilation and terminal startup in Chrome/WASM.
    Copy Drop4 score rows before formatting to avoid an RV64 TinyCC warning.
    End Wumpus's prompt line when quitting or reaching end of input.

*   Link demo guides and source provenance to GitHub at the release tag, or
    source commit for local and manual test builds. Remove Pandoc and the
    separate documentation rendering setup.

*   Align the demo file viewer and editor with matching heights and aligned
    labels and transfer controls.

*   Keep the demo's indented file tree synchronized with host and guest 9p
    changes, preserving selection and scroll position. Remove Refresh tree;
    copying to the editor and saving back remain explicit actions.

*   Enable Linux ISA discovery fallback during QEMU demo image preparation.
    Ubuntu 24.04's QEMU 8.2 supplies the legacy `riscv,isa` property; accepting
    it lets Linux enable floating-point state before starting Alpine userspace.

*   Build and test the Alpine demo against the exact release archive before
    publication, then deploy it to GitHub Pages. Add manual Release modes:
    `test` produces downloadable runtime/demo artifacts without publication;
    `publish` releases from main and can retry Pages using an existing release's
    archive after verifying its tag's commit. Link the hosted demo from README.

*   Define the current JavaScript embedding boundary with private runtime and
    storage internals, checked VM states/device inputs, and client-only generated
    declarations. Remove the redundant `start()` alias and unused raw startup
    exports. Preparation reserves the runtime before downloads, rejects overlap,
    and cleans up failures; cancelled loads cannot replace a later VM. Native
    and Chrome probes exercise the public facade as well as internal storage.

*   Decode console UTF-8 incrementally per runtime across host imports and
    queued output. Halt flushes truncated sequences; reset/destroy retire them.
    Tests cover split characters, separate VMs, memory growth, and lifecycle
    boundaries without retaining WASM byte views.

*   Consolidate embedding documentation into call contracts in `API.md`,
    narrated workflows in `HOWTO.md`, and overview/scope in README. Absorb the
    deployment guide into HOWTO and label storage/protocol guides as internal
    references. Package both client guides. Add explicit local
    `make check-release` for core checks and actual archive validation/loading;
    GitHub remains release-only, with no cross-release compatibility promises.

*   Separate historical guest images and shared client source from core builds,
    tests, and release automation. Own the build-only TypeScript compiler and
    Chrome probe harness here. Package the standalone image splitter and the
    deployment, storage, and protocol guides; keep contributor setup separately
    in `BUILDING.md` and validate archive contents by required filenames.

*   Add `make demo`: a plain release-only embedding app with a QEMU-prepared
    Alpine EROFS disk, tmpfs overlays, passwordless demo login/doas, and TinyCC
    BSD game workspaces shared through resident 9p. CDN terminal/editor controls
    expose explicit file transfers and VM, disk, and share lifecycles.
    `RELEASE_ARCHIVE` builds from a downloaded archive without parent inputs;
    `make test-demo` provides separate Chrome/WASM guest acceptance.

*   Flatten Rust source modules around namespace, protocol, disk storage, and
    copied host ABI boundaries. Consolidate split helpers and inline their
    implementation tests; move storage and protocol guides to `STORAGE-ABI.md`
    and `NINEP.md`. Replace the 9p backend trait with a concrete resident
    endpoint and remove unused asynchronous transport, pending descriptors,
    generations, and completion polling. Rust callers now use
    `ninep::SharedFilesystem`, `ninep_protocol::NinePEndpoint`, `block_storage`,
    `block_abi`, and `filesystem_abi`. Guest behavior and scalar WASM exports
    remain unchanged.

*   Removed PMP enforcement from memory accesses, page walks, and TLB fills.
    PMP CSRs retain read/write masks and locks for firmware compatibility;
    stored PMP permissions have no effect. Removed decoded range storage and
    rebuilding. Native and raw-WASM probes cover unrestricted loads, stores,
    instruction fetches, cache-block zeroing, and retained CSR behavior.
    The prior fixed-image xv6 compile experiment measured a 3.53% runtime
    reduction without checks (85.7975 to 82.7725 seconds).

*   Decode PMP ranges and M-mode permissions when CSRs change instead of on
    every access check, retaining CSR priority, partial-match faults, locks,
    and TLB invalidation. Empty and inverted TOR ranges now match no addresses.
    Shared native and raw-WASM probes cover these rules. The optimized WASM
    interpreter and cached store helper remain unchanged apart from call
    indices; the smaller permission checker is inlined into memory miss paths.
    Four fixed-image xv6 compile profiles per variant averaged 89.055 seconds
    before optimization, 85.7975 with cached PMP ranges, and 82.7725 in an
    experimental build that bypassed all checks while retaining PMP CSRs.
    Optimization reduced runtime by 3.66%; retaining optimized enforcement
    still cost 3.025 seconds, or 3.65% relative to the unchecked build. Reverse
    order saved-artifact controls reproduced the difference. Baseline PMP self
    samples averaged 5.393 seconds; interpreter self samples stayed near
    78.6–78.7 seconds across variants. Production retains PMP enforcement;
    the unchecked build is a measurement artifact rather than a runtime option.

*   Kept instruction retirement accounting in a local C interpreter accumulator,
    publishing it at CSR accesses and CPU-run exits. Optimized WASM has three
    counter store sites instead of 55. RV64 WASM high-half multiplication now
    uses 32-bit limbs rather than general 128-bit multiply helpers; native
    builds retain wide arithmetic. Shared native and raw-WASM probes cover
    counter writes, overflow, traps, handoffs, and 272 multiplication pairs.
    Four fixed-image xv6 compile profiles per variant averaged 95.1825 seconds
    before optimization, 92.3125 after retirement accounting, and 88.855 with
    both changes, a 6.65% total reduction. Interpreter self samples averaged
    84.937, 82.086, and 78.397 seconds. The multiply change's 3.75% incremental
    reduction repeated with saved-artifact controls, but its cause is not
    isolated: sampled multiply helper time was only a few milliseconds. The
    optimized interpreter's linear-memory stack reservation fell from 80 to
    32 bytes with limb multiplication.
    Removed the historical C profiler path and added capture names and
    directories for retaining Riscbox results.

*   Updated the pinned Linux kernel to 6.18.55 LTS, OpenSBI to 1.9, and
    U-Boot to 2026.07. Disabled U-Boot's board-init hook to match the upstream
    QEMU RISC-V configuration; Alpine ISO EFI boot passes natively and in Chrome.

*   Updated Risclet for Exam's canonical read-only client-core mount and explicit
    VM transitions. Example switches retain snapshots and disk overlays; Reset
    uses the shared reset API to restore originals. Builds use local runtime
    declarations and report stale shared dependencies without installing them.
    Shared test targets use temporary writable copies of the mounted source.
    Assembly files inherit the shared teaching-dialect highlighter.

*   Extracted shared browser client source into `client-core/` and migrated
    Risclet to its editor, terminal, file views, snapshots, and VM session.
    Added image replacement, final-snapshot persistence hooks, portable
    browser/WASM tests, guarded subtree synchronization, and a self-contained
    exam migration guide. Applications retain independent entry points,
    navigation, persistence, policies, and distributions.

*   Migrated Risclet from ghostty-web to pinned Wterm 0.5.4 with its Ghostty
    core, DOM rendering, connected box strokes, and live-screen history clipping.
    Added fractional-scale pixel, clear/reset, paste, idle, and resize checks.
    Sync writes dirty editor text to 9p; autosync now debounces thirty seconds
    after the latest edit, matching exam's fallback timer.

*   Example switches use orderly guest poweroff, snapshot outgoing namespaces,
    restore independent example work, and retain disk overlays in one VM.
    Snapshots preserve binary files, empty directories, symlinks, hard links,
    permissions, ownership, and access/modification times. Reset remains forced
    recovery: halt, cold-reset RAM, discard overlays, and restore originals.
    Added synchronous filesystem attribute updates with raw-WASM validation.

*   Consolidated platform storage in Rust. HTTP disks use a bounded clean cache
    and sparse sector overlays; synchronous writes never fetch missing chunks.
    VM-owned array disks write through directly. Powered-off host reads return
    resident copies or promises for HTTP misses; all writes are synchronous.
    Added preparation without boot, explicit HTTP overlay discard, and cold
    reset while retaining bytes. VirtIO remains independent of the store.

*   Made 9p entirely resident and synchronous. Configured named shares are
    automatic; host and guest use the same tree. Removed source loaders, seed
    plugins, standalone handle binding, and TypeScript block providers. The
    single deployable adapter includes storage facades and declarations.
    Destroy invalidates every share/disk; reboot preserves their contents.

*   Risclet uses one VM and share across examples. Application downloads cache
    complete originals. Switching or Reset clears edits, RAM, and disk changes;
    Reboot requests an orderly guest reboot with retained state.

*   Enabled RISC-V ISO boot through U-Boot EFI scanning, FAT, and El Torito
    boot images. Linux now includes its EFI stub, compressed initramfs loading,
    FAT/VFAT, ISO9660 with Rock Ridge/Joliet, loop devices, and SquashFS with
    zlib/XZ/Zstandard. Validated Alpine standard 3.24.2 riscv64 through EFI,
    GRUB, login, ISO9660/FAT reads, and shutdown on Riscbox and in Chrome.
    The rebuilt kernel also passed EFI boot and ISO9660/FAT/SquashFS reads
    from an ISO with only an El Torito boot catalog and no GPT.
    Added optional native and browser ISO acceptance tests; browser coverage
    selects host-array or split HTTP media.

*   Buffered Risclet editor writes with a bounded thirty-second flush deadline,
    revision acknowledgements, retained failed edits, automatic retry, and
    conflict decisions before external changes replace dirty text. File and
    example selection and VM interaction flush first; late reads preserve newer
    edits. Instruction image changes refresh the rendered document. Terminal
    input queues batches with partial-acceptance retries and retires input at VM
    lifecycle boundaries; reboot controls disable during the restart.

*   Completed the Rust 9p migration and added `make test-images` for reproducible
    deployed Risclet/Chrome and native Alpine acceptance. Coverage includes
    preboot host access, lazy HTTP success/failure, guest-created files, host
    replacements, editor and guest notifications, renamed directory paths,
    guest reboot/shutdown, namespace reset with VM remount, and destroy/rebind
    while an older host read is pending. Browser probes run with normal timers
    and MessageChannel tasks rather than advancing virtual browser time.

*   Migrated Risclet to Rust filesystem handles and promise-based editor,
    file-tree, instruction, and notification operations. Example manifests
    publish file sizes; bodies load only on demand. One WASM runtime retains
    all examples across VM lifetimes. Switching cancels pending startup and
    guards late UI results; inactive bindings can select another handle.
    Rebuilt Risclet, Alpine, and xv6 profile distributions with the Rust facade.

*   Replaced the browser TypeScript 9p server with a promise-based `Filesystem`
    facade over the Rust namespace and 9P2000.L sessions. Host operations work
    before boot, reject with Linux errno, and retain state across VM lifetimes.
    Source plugins load on demand; subscriptions carry exact numeric origins.
    Removed JavaScript protocol-server registration, response hints, and the
    microtask reply-wait loop. Real WASM/Chrome tests cover host source races,
    pinned reads, failures, resets, and guest wakeups through the adapter.

*   Added raw WASM filesystem handles with whole-file host operations,
    directory and metadata snapshots, atomic seed installation, on-demand
    source tickets/completions, and change events with 64-bit host origins.
    Pending host reads pin their inode through rename, unlink, and path reuse;
    reset invalidates them explicitly. VM attachment guards reject a second
    live VM while permitting shared endpoints, and release on destroy or
    failed startup. Added native and deployed-WASM ABI regression probes,
    including asynchronous guest reads through a non-PIE firmware program.

*   Connected Rust 9p sessions to VirtIO and the browser runtime's internal
    filesystem registry. Resident requests complete within the notifying CPU
    run; external loads use explicit tickets dispatched between activations.
    Completion draining orders flush retirement before `Rflush` and polls
    shared endpoints after mutations. Registered trees remain available before
    boot and across VM reset, shutdown, destroy, and recreation. Added real-ring
    CPU probes on native and Node/Chrome WASM targets, plus an Alpine mount,
    file-operation, lazy-load, and shutdown acceptance test.

*   Added a standalone Rust 9P2000.L endpoint with the supported operation
    matrix, explicit lazy-load submissions and completion queues, filesystem
    identity/generation checks, and separate namespace/device/session resets.
    Guest file I/O operates on retained inodes and requested ranges. Corrected
    partial walks, open access modes, existing-file create flags, attribute
    validity masks and nanosecond timestamps, directory cookies, and lock
    owner reporting. Added protocol regressions and executable Node/Chrome
    WASM coverage.

*   Corrected the standalone Rust 9p namespace's process/client lock ownership,
    partial unlocks, and range conversion. Supplied epoch time explicitly for
    raw WASM; lazy loading preserves file timestamps and QID versions, and
    manifest timestamps survive tree assembly. Namespace replacement assigns
    fresh root QIDs. Reverse links resolve notification paths, bounded event
    history signals rescan on overflow, and typed host origins support editor
    filtering. Load initiation distinguishes started and joined readers.
    Added native regression coverage and executable Node/Chrome WASM probes.

*   Restored decayed P99 guest-clock skew while retaining lead carryover and
    extended quantum budgets. Carried quanta use the slower of the P99-skewed
    guest clock and the mapping implied by the previous runnable quantum's
    observed cycle rate. Timing logs now include interval mean and standard
    deviation of runnable quantum emulated Mcycles/s.

*   Used the faster of the long-term cycle-rate estimate and the previous
    runnable quantum's observed rate when guest-clock lead extends a quantum's
    cycle budget. Guest-time mapping and ordinary budgets remain on the
    long-term estimate.

*   Extended runnable quantum targets and cycle budgets by carried guest-clock
    lead, so a quantum that advances guest time ahead of the host gives the
    next quantum a correspondingly larger execution budget.

*   Stopped timing debug reports when a VM powers off.

*   Made `make` update the complete release archive incrementally. Kernel,
    OpenSBI, and U-Boot default builds now produce hash-named gzip assets,
    which the archive includes. Image Makefiles track their deployments and
    provide clean targets; xv6 profiling is an explicit target that saves
    streamed logs and CPU profiles under `images/xv6-profile/profiles/`.

*   Changed Risclet to load the explicit custom Linux kernel through OpenSBI
    without U-Boot. Its EROFS root no longer stores a kernel or extlinux
    configuration; tmpfs supplies writable `/tmp`, `/var`, and `/home` layers.
    Updated the guest MOTD instructions for Risclet and make.

*   Kept Chrome/WASM network integration testing in the local development
    checks while limiting GitHub release validation to unit tests, type checks,
    Clippy, and builds. The network probe now starts after WebSocket carrier
    comes up, avoiding an outbound-frame race during browser startup.

*   Disabled U-Boot's unused EFI capsule host tool so release builds do not
    require GnuTLS development headers.

*   Stabilized the Chrome network integration test during release builds by
    waiting for process closure and retrying temporary-profile cleanup while
    Chrome child processes finish writing.

*   Switched the xv6 profile browser page to the TypeScript HTTP block
    provider. It resolves the deployed configuration and manifest URL, then
    supplies the provider and sector capacity to the existing host block
    connector. The deployment configuration keeps its content-addressed disk
    reference for the image builder. In one headless Chrome run, the xv6
    profile reached `XV6_PROFILE_BUILD_COMPLETE`; guest `time make` reported
    1m 42.71s. The HTTP provider now binds native browser `fetch` correctly
    when no custom fetch function is supplied.

*   Added a parallel TypeScript split-HTTP block provider using the existing
    manifest format, a bounded clean-block cache, and session-local CoW
    clusters. A fresh-profile Chrome Alpine login used 10 blocks (5 MiB) on
    each HTTP path: 0.72 seconds with either provider in single runs. Reported
    JS heap at login was about 6.1 MiB for Rust HTTP and 8.2 MiB for the new
    provider. The Rust HTTP path remains available.
*   Added a direct write-through `Uint8Array` block provider. Its capacity is
    the array's whole 512-byte sectors, its reads return copies, and its data
    survives VM reset and remains owned by the host after teardown. In Chrome,
    Alpine wrote a file, shut down, booted again on the same array, and read
    the file before teardown.

*   Added parallel host-backed VirtIO block transport. Resolved drive entries
    select registered browser providers in guest order beside existing HTTP
    drives. Sector requests cross the raw WASM ABI with device, generation,
    and request IDs; malformed replies and provider errors become guest I/O
    errors. Reset retires late work and destroy closes providers. A prepared
    Alpine guest booted from a host byte array, wrote to it, shut down, and
    booted again with the same provider.
*   Corrected the timing report's carried guest milliseconds to show the latest
    lead sample instead of summing overlapping lead samples across a report interval.
*   Removed guest-clock catch-up waits and adaptive skew from execution.
    Quanta keep their cycle budgets and start from the later of host time and
    the previous guest time. Timing diagnostics retain variance
    samples and report carried guest time.
*   Added automatic GitHub releases when the workspace version increases.
    Both Rust crates inherit one version. A single gzip level 9 archive holds
    deployable WASM, browser modules, the pinned Linux, OpenSBI, and U-Boot
    builds, and the API documentation without sample images or build scripts.
*   Added `startFromUrl` and `startResolved` browser startup APIs. JavaScript
    parses deployed configuration syntax, supplies defaults, and resolves
    asset URLs before passing a validated resolved configuration to Rust. The
    supplied browser pages use the new path; the legacy `start` ABI remains.
*   Added guest-initiated reboot and retained guest poweroff on the QEMU
    `virt` syscon device. Host APIs now deliver soft shutdown and reboot input
    events, force halt/reset, boot a halted VM, and destroy it. In-place reset
    preserves block contents and host connections while resetting CPU and
    device interface state. The browser adapter reports lifecycle causes and
    reset notifications for terminal and framebuffer integrations. Prepared
    Alpine and Risclet images handle soft requests through BusyBox `acpid`.
    The Risclet reboot button now resets its existing VM and 9p sessions.
*   Trimmed pinned U-Boot 2025.01 to the Riscbox VirtIO MMIO block platform,
    ext4 and EROFS readers, and extlinux boot. Whole-disk Risclet EROFS boot
    remains the first path, with a bootflow scan for partitioned images.
    Removed unused network, PCI, USB, video, EFI, FAT, and ISO support. The
    raw binary is 339,848 bytes (186,778 bytes with gzip), down from roughly
    950 KiB in the general build; ISO boot is deferred.
*   Tuned the pinned OpenSBI 1.6 `fw_dynamic.bin` build for Riscbox's one-hart
    ACLINT, PLIC, UART, and syscon-reset platform. The raw firmware shrank
    from 273,472 to 135,616 bytes. Browser distributions now gzip it under
    names derived from the uncompressed hash; the measured compressed size is
    58,865 bytes, down from 91,853 bytes for the generic image.
*   Described the existing local interrupt register map as separate ACLINT
    MSWI and MTIMER devices in the guest device tree. OpenSBI discovers the
    current addresses through the modern bindings; the one-hart interrupt and
    timer behavior remains unchanged.
*   Suppressed OpenSBI and U-Boot startup messages, removed the U-Boot boot
    countdown, and identified the Riscbox platform by its device tree model.
*   Made the Risclet demo disk self-booting: pinned upstream S-mode U-Boot,
    built with EROFS support, loads the custom Linux Image from the same
    read-only EROFS filesystem that Linux mounts as root. Linux's early console
    uses UART.
*   Added tracked Makefiles, versions, and configurations for OpenSBI and
    U-Boot. Their pinned source archives, trees, and build products are
    fetched and built lazily. Image setup and deployment use the built OpenSBI
    firmware instead of a host-installed binary.
*   Clear the Risclet demo terminal viewport when rebooting the VM.
*   Switched image deployments and QEMU setup to OpenSBI `fw_dynamic.bin`.
    The reset ROM supplies dynamic next-stage information. Boot configs may
    omit firmware for direct M-mode boot and override firmware, kernel, initrd,
    and device-tree load addresses. Firmware and kernels accept gzip input;
    initrds remain opaque. The loader rejects out-of-RAM and overlapping
    image regions before writing them.
*   Raised the initial HTTP block memory cache limit to 64 MiB and use browser
    `force-cache` for content-hash-named boot and disk assets.
*   Set the default execution quantum target to 20 ms and split HTTP disk
    chunks to 512 KiB. Risclet and xv6 profile now convert their completed ext4
    setup images to read-only EROFS distributions, with tmpfs-backed `/tmp`,
    `/var`, and `/home` writes. Enabled EROFS, OverlayFS, and tmpfs xattrs in
    the custom kernel. The xv6 profile page follows console output. A full
    headless Chrome compile on the EROFS image completed in 102.4 seconds.
*   Made guest-clock skew adaptive using the exponentially decayed P99 of
    runnable quantum thresholds. Skew and cycle-rate estimates now share a
    ten-second half-life. The default quantum target is 50 ms, the custom Linux
    kernel uses 100 Hz, and split HTTP disks use 1 MiB chunks with layout-aware
    content names. Timing logs retain cumulative skew percentiles and show the
    skew applied to the last completed quantum. A full headless Chrome xv6
    compile completed in 101.6 seconds in the development environment, with
    32 ms total catch-up delay and a median timer interval near 10 ms.
*   Added `guestClockSkew` (default `0.20`) to slow guest-clock advancement
    within each quantum while keeping its cycle budget unchanged. Timer
    deadlines use the same integer mapping. Timing diagnostics now report the
    interval maximum and boot-to-current 50th, 90th, and 99th percentiles of
    the skew needed to avoid potential zero-skew catch-up waits.
*   Scheduled runnable browser quanta through `MessageChannel` tasks instead of
    repeated zero-delay timers. A full headless Chrome xv6 compile run fell from
    156.1 to 121.9 seconds in the same environment, with negligible WFI time
    during compilation. The profile harness can enable timing logs with
    `RISCBOX_PROFILE_TIMING=1`.
*   Excluded disabled CLINT and supervisor timer compares from future-deadline
    selection, so browser timing diagnostics do not report near-infinite timer
    intervals while those timers are disabled.
*   Enabled browser timing diagnostics in the Risclet demo and added a dedicated
    xv6 compile benchmark page with diagnostics enabled. Both static
    distributions can be served from `images/` for browser testing.
*   Standardized browser scheduling names across C, Rust, the raw WASM ABI,
    JavaScript, tests, and documentation. An execution quantum contains one or
    more CPU runs and may cross host-service boundaries. Renamed the public
    `timesliceMs` option to `targetQuantumMs` and the raw WASM turn exports to
    quantum exports. The browser adapter exposes `runQuantum()` in place of
    the ambiguous `run()` wrapper and rejects the old duration option with a
    migration error. Removed the unused direct-run scheduling policy, its
    duplicate machine and RTC delay helpers, and an obsolete host-scheduling
    callback in the example UI. Timing diagnostics now report emulated
    Mcycles/s instead of approximate MIPS. The C callback interface is now
    named `PlatformCallbacks`, and queued browser input lives in
    `browser_input.rs`.
*   Moved quantum cycle budgets, cycle-rate calibration, precise timer deadline
    arithmetic, and repeated CPU runs into Rust. JavaScript supplies host epoch
    time and whole-quantum monotonic elapsed time, dispatches host actions
    between WASM activations, and schedules browser wakeups.
*   Calibrated quantum cycle budgets from complete-quantum cycle and elapsed-time
    samples with a five-second active-time half-life. Guest time advances in
    10 MHz ticks from cycles at a fixed rate within each quantum; timer writes
    exit the core and subsequent CPU runs target the next precise deadline.
    The target quantum duration defaults to 10 ms, WFI wakeups cap at 100 ms,
    and a guest-clock lead delays the next quantum until host epoch time catches
    up. Opt-in timing diagnostics report rate, CPU runs per quantum, timer
    intervals, WFI sleep time, and catch-up waits.
*   Added an early host-service exit after guest MMIO requests for 9p and HTTP
    block work. The browser adapter resumes unused quantum cycles after
    resident 9p replies and replaces WFI wakeups when asynchronous replies
    arrive. 9p sessions can hint that a request will settle through microtasks;
    the adapter logs 20 consecutive empty yields and recovers. Removed the
    custom `schedule(milliseconds)` option and changed the custom 9p request
    interface to include `expectResponse`.
*   Load raw or gzip-compressed kernels at the existing boot address, with
    decompressed size bounded by the RAM and initrd layout. Image deployments
    now publish `gzip -9` kernels under names derived from the uncompressed
    kernel hash; QEMU image preparation continues to use the raw kernel.
*   Migrated architectural CPU, privileged, memory-translation, atomic,
    compressed, scalar-extension, and floating-point probes to guest programs
    executed by `tinyemu-core` in `tests/tinyemu_architecture.rs`. Added TinyEMU-owned RAM tests for bounds,
    read-only regions, and dirty tracking. Removed the parallel Rust CPU,
    SoftFP, physical-memory implementations and their reference-only tests;
    VirtIO transport tests now adapt the production C RAM interface. No
    production C execution or memory path changed.
*   Changed browser scheduling to request immediate continuation while the
    guest is runnable and a bounded CLINT, supervisor timer, or RTC delay while
    it waits. The existing xv6 profile image completed and shut down in a
    105.333-second V8 profile, down from 161.939 seconds with the previous
    fixed delay; idle sampled time fell from 40.714 to 7.036 seconds. The
    recorded archived C profile is 97.400 seconds. The new trace and console
    log are retained as `riscbox-scheduler` artifacts beside those baselines.
*   Moved machine callback errors and run outcomes to the TinyEMU boundary,
    interrupt bits to the platform module, and shared guest-memory types beside
    the TinyEMU-backed RAM bridge. Production C execution and memory paths are
    unchanged.
*   Moved production CPU instruction execution, CSR/VM/TLB handling, SoftFP,
    and physical RAM into a freestanding TinyEMU C core. Rust retains machine
    setup and devices and entered C for coarse CPU runs, crossing back for
    MMIO. Clang builds the C core directly for native tests and raw WASM;
    Rust's allocator backs C allocations without Emscripten or libc imports.
    Alpine boot through login and shutdown and xv6 full usertests pass.
*   A fresh production-WASM trace and xv6 compile profile found the flattened
    interpreter at 203.275 profile seconds against TinyEMU's 98.558 seconds.
    This is a 23.2% reduction from the previous Riscbox result and moves the
    ratio from 2.80 to 2.06. The remaining likely hot-loop costs are cursor/PC
    continuation, page-tail selection, and exact per-instruction budgets.
*   Flattened the remaining common interpreter hot paths toward TinyEMU's loop:
    validated instruction and data accesses now use one unaligned scalar arena
    operation, page chunks advance a linear arena cursor without repeated page
    masking, architectural PCs are reconstructed only where demanded, and WASM
    aggressively inlines cached memory and common integer/compressed helpers.
    Counter bookkeeping now derives cycle deltas from one remaining-cycle value
    while retaining exact `Cpu::run` budgets and precise SYSTEM visibility.
    Page refill distinguishes a complete instruction ending at the page
    boundary from a 32-bit instruction straddling the final halfword,
    preventing an unchecked fetch beyond the validated page.
*   Directed LLVM to inline the private instruction dispatcher into its single
    WASM call site while retaining the typed Rust execution interface. The
    prepared xv6 workload completed at a 255.576-second guest timestamp and
    264.566 profile seconds, down 11.6% and 11.3% from the previous 289.095 and
    298.194-second results. The paired TinyEMU profile completed in 94.597
    seconds. Generated-code inspection confirmed that LLVM removed the
    dispatcher call and material typed-outcome transfer while retaining the
    structured Rust source interface.
*   Reworked the Rust interpreter around TinyEMU-style page chunks. Sequential
    execution now resolves the execute TLB once per chunk, fetches one aligned
    word with a checked cross-page slow path, keeps PC and counter deltas local,
    and samples interrupts and device events only at explicit boundaries.
    Aligned TLB-hit RAM accesses use isolated unchecked fixed-width helpers
    after complete-page validation; misses, MMIO, page walks, misalignment, and
    mapping changes remain checked.
*   Reduced the prepared xv6 compile workload from the previous 362.416-second
    guest timestamp and 371.725-second V8 profile to 289.095 and 298.194
    seconds, respectively, a further reduction of about 20%. The paired
    TinyEMU run completed at 93.728 profile seconds. The optimized WASM artifact
    is 320,895 bytes.
*   Reduced the prepared xv6 compile workload from 520.185 to 362.416 guest
    seconds with safe fixed-width RAM fast paths and measured arithmetic
    dispatch inlining. Generated WASM now uses direct scalar accesses instead
    of generic copies, retains checked arena bounds, and no longer repairs `x0`
    after every instruction because all register writes already reject it. A
    differential test compares TLB-fast execution with the checked bus path.
*   Added a reproducible Alpine xv6 kernel-only compile image and Node/V8
    profiling harness for comparable Rust Riscbox and archived TinyEMU WASM
    runs. The image uses native guest RISC-V build tools, excludes `fs.img`,
    and shuts down automatically after emitting a completion marker.
*   Completed the browser network path with a dependency-free TypeScript
    WebSocket adapter and a documented binary Ethernet protocol. The adapter
    tracks carrier, bounds browser send buffering, validates messages, and
    reconnects with bounded backoff; distributions include its JavaScript and
    declarations.
*   Hardened VirtIO network handling with per-VM locally administered MAC
    addresses, MAC and status feature negotiation, configuration interrupts,
    bounded FIFO ingress, reset cleanup, nonfatal packet loss, and validation
    of unsupported transmit offload headers.
*   Added focused Rust and TypeScript coverage plus a local Node origin stub
    that boots a non-PIE network firmware probe in temporary-profile headless
    Chrome against the real WASM. The probe exercises device-tree discovery,
    feature negotiation, carrier, and bidirectional Ethernet frames.
*   Simplified VirtIO 9p to one asynchronous request/completion model after the
    last synchronous Rust backend was removed. Request buffers now move into
    host actions while retained descriptors store only their protocol tags.
*   Exposed VirtIO console resize notifications to browser hosts through
    `runtime.consoleResize()` and the raw `riscbox_console_resize` export.
*   Consolidated project documentation around stable agent guidance,
    user-facing documentation, historical changes, and current development
    plans.

2026-09-20
----------

### Generic browser 9p service

*   Replaced the legacy `file`, `socket`, and `js9p` filesystem configuration
    forms with `{ server, tag }` and a host registry of generic 9P2000.L
    servers. Removed the proprietary Rust HTTP 9p backend and command-file
    protocol. The legacy encrypted HTTP filesystem helpers and their crypto
    dependencies were later removed; split HTTP-backed block disks remain.
*   Made VirtIO 9p concurrent. The transport retains bounded descriptor chains
    by typed request ID, accepts out-of-order reply and suppression outcomes,
    validates complete message envelopes and tags, and retires endpoint
    generations on reset without touching stale guest memory.
*   Added explicit open, request, completion, suppression, failure, and close
    actions across the machine, raw WASM ABI, and JavaScript adapter. The
    adapter copies host-owned buffers, prevents WASM reentry, preserves
    settlement order, and isolates independently connected sessions.
*   Added an authoritative TypeScript 9P2000.L server under `js/p9/`. Shared
    filesystem state is separate from session state, so clients reuse fid and
    tag values safely. `Tversion` resets a session; `Tflush` handles response
    suppression and immediate tag reuse.
*   Added stable inode/QID identity, hard links, open-unlink lifetime,
    monotonic directory cookies, logical-byte and metadata quotas, shared
    POSIX byte-range locks, atomic namespace mutations, and explicit unsupported
    operation errors.
*   Added typed lazy seed plugins, shared in-flight loads, retained load
    failures with explicit retry, content-revision race protection, and
    application operations with discriminated results and change events.
    Included HTTPS-manifest and pre-downloaded-tar plugin examples.
*   Validated two Linux mounts backed by one server under `cache=mmap` and
    `cache=none`, cross-client mutation, unmount/remount, one client closing
    while another continued, and VM restart with outstanding asynchronous work.
*   Reduced the optimized WASM artifact from 411,449 bytes before removal of
    the legacy backend to 319,720 bytes. The final adapter was 13,825 bytes;
    generated 9p JavaScript and declarations were 64,896 and 12,816 bytes.

### Supplied 9p server decisions

*   Rust owns VirtIO transport validation and lifecycle only. Servers own
    protocol negotiation, tags, fids, flushes, errors, and filesystem state;
    Linux owns client caching policy.
*   Each configured endpoint receives a fresh session, while multiple sessions
    may share one filesystem. Runtime endpoint generations and server session
    generations independently prevent stale asynchronous work from committing.
*   JavaScript's synchronous commits provide mutation atomicity, but operations
    revalidate session and inode revisions after awaits instead of serializing
    the filesystem behind one promise.
*   Seed plugins define a complete immutable namespace and one opaque body
    loader. Successful buffers transfer into ordinary mutable inode storage;
    refreshing a deployment creates a new filesystem instance.
*   The supplied server is for trusted clients. It records Unix metadata but
    does not provide authentication, isolation, persistence, cache invalidation,
    leases, or proprietary overlay behavior.

2026-09-19
----------

### Rust becomes the implementation

*   Made the Rust workspace the root implementation and moved the complete
    former C implementation under `c/` as a reference-only archive. The archive
    ceased to be a build dependency, compatibility target, or validation
    surface.
*   Moved the emulator crate to conventional `src/`, added the
    `riscbox-wasm/` raw-export crate, replaced the production image splitter
    with a typed Python tool, and made the root-owned kernel a distribution
    artifact consumed by image definitions.
*   Completed the raw WASM browser runtime with explicit HTTP request/completion
    queues, console and device events, framebuffer dirty rectangles, wall-clock
    injection, and synchronous Web Crypto entropy for both `/chosen/rng-seed`
    and VirtIO RNG.
*   Added regression coverage found by a C-to-Rust workflow audit: SoftFP
    cancellation and subnormal division, in-slice interrupt changes, browser
    input backpressure, VirtIO receive wakeups and block completion, large HTTP
    disks and requests, scalar decode/discovery, and tablet scaling.
*   Changed deployments to content-derived boot and disk names, retained old
    generations until explicit cleanup, replaced configuration last, fetched
    configuration with `no-store`, and revalidated programmatically loaded WASM
    for each VM start.

### Browser-runtime decisions

*   Browser I/O uses explicit queues. HTTP block reads retain their VirtIO
    descriptor until the matching asynchronous completion arrives.
*   Framebuffer events reference bytes in the fixed WASM arena and carry dirty
    rectangle geometry and stride. The host consumes the zero-copy view during
    the callback.
*   Browser epoch milliseconds cross the raw ABI as low and high 32-bit words,
    avoiding an i64/BigInt boundary while preserving exact JavaScript values.
*   Entropy comes from one explicit host source: operating-system entropy in
    native tests and bounded synchronous Web Crypto fills in the browser. No
    guest-visible pseudorandom generator was added.

2026-09-18
----------

### Rust port completion

*   Reimplemented the RV64 CPU, Sv39 memory system, SoftFP, platform, VirtIO
    devices, browser storage, configuration loader, raw WASM ABI, and browser
    integration in Rust.
*   Adopted a grow-during-construction fixed memory arena with validated `u32`
    offsets, explicit invalidation records, and cached guest-page to arena-offset
    translations.
*   Kept floating-point values as raw bits across CPU and SoftFP boundaries.
    Integer algorithms provide identical native/WASM rounding, flags, NaN
    behavior, and subnormal handling; the CPU owns architectural state and NaN
    boxing.
*   Kept devices as concrete machine-owned state. MMIO updates interrupt levels
    and host event buffers; scheduler boundaries apply CPU interrupt lines.
    Injected timer ticks and wall-clock time keep tests deterministic.
*   Ported only the modern VirtIO MMIO transport. Descriptor chains are fully
    validated before dispatch, receive queues wait for explicit ingress, and
    block, network, and 9p services use explicit backend boundaries.
*   Used raw Rust WASM and a handwritten compatibility adapter instead of
    Emscripten, WASI, `wasm-bindgen`, or an async Rust runtime. The main emulator
    crate remained safe Rust; stable unmangled exports live in the boundary
    crate.
*   Added narrowly configured RustCrypto AES, CBC, PBKDF2, and SHA-256 support
    for legacy encrypted HTTP storage. Default features were disabled; the
    resolved graph contained 13 transitive crates and omitted allocator,
    password-format, randomness, and zeroization features.
*   Preserved the CodeGrinder-derived Risclet interface with CodeMirror,
    Split.js, CommonMark, and an xterm-compatible terminal while removing its
    RPC, protobuf, and grading workflows. Static examples and `doc/doc.md` are
    served from a browser-owned 9p tree.
*   Completed native component tests, strict checks, WASM tests, current xv6
    user tests, Alpine 3.24.2 login and clean shutdown, and Chrome 152 browser
    boot validation.

### Architecture decisions

*   Production targets bare `wasm32-unknown-unknown`; native Rust is a test and
    image-preparation environment rather than an emulator product.
*   Guest addresses remain `u64`; fixed-arena storage uses validated `u32`
    offsets. JavaScript calls, allocations, and uncommon checks stay out of hot
    CPU and RAM paths.
*   The interpreter, memory, SoftFP, and configuration parser use direct
    implementations. Dependencies remain exceptional and require review of the
    complete resolved graph.
*   Specifications and QEMU `virt` behavior define compatibility. The archived
    C implementation is historical evidence, not expected behavior.

2026-09-11
----------

*   Added a native raw 9P2000.L endpoint connected to a Unix-domain server and
    a diod-backed Risclet demonstration with a read/write student directory.
*   Raised the VirtIO 9p queue capacity for Linux scatter/gather requests while
    retaining the smaller default for other devices.
*   Added the original browser `js9p` endpoint and in-memory JavaScript server,
    host-side file operations, and change notifications. These interfaces were
    superseded by the generic concurrent service on 2026-09-20.

2026-09-07
----------

This release established the focused RV64 fork based on TinyEMU 2019-12-21.

*   Renamed the project and user-visible interfaces from TinyEMU/temu to
    Riscbox.
*   Reduced the CPU to RV64, the MMU to Sv39, and the platform to one hart;
    removed x86, RV32, RV128, Sv32, Sv48, and Windows paths; and made vectors
    and hypervisor support explicit non-goals.
*   Moved the machine to the QEMU `virt` memory map and boot protocol, including
    the low reset vector, DRAM/FDT layout, OpenSBI handoff, and standard device
    tree bindings.
*   Added the NS16550A UART, standard PLIC and CLINT layouts, SiFive test
    finisher, QEMU VirtIO vendor ID, Goldfish RTC, and VirtIO block ID requests.
*   Implemented PMP, supervisor timer compare, Svadu, Svinval, Svnapot, Svpbmt,
    current counter and privilege behavior, and focused RVA23-era scalar
    extensions used by OpenSBI, Linux, and xv6.
*   Corrected LR/SC and AMO semantics, Sv39 PTE validation, MPRV return,
    counters, high multiplication, FMIN/FMAX, HTTP bounds, configuration
    ownership, and writable FDT placement.
*   Validated current xv6 through its user tests and Alpine 3.24.1 through
    OpenSBI to a login prompt in native, sanitizer, and browser builds.

TinyEMU history
===============

2019-12-21
----------

*   Added the complete JSLinux demo and RISC-V initrd support.
*   Corrected RISC-V FMIN/FMAX instructions.

2018-09-23
----------

*   Added separate RISC-V BIOS and kernel support.

2018-09-15
----------

*   Renamed the project to TinyEMU (`temu`) and added a single executable for
    all emulated machines.

2018-08-29
----------

*   Added compilation fixes.

2017-08-06
----------

*   Added JSON configuration, SDL display, VirtIO input, PCI/VirtIO PCI,
    user-mode networking, and JavaScript terminal and file integration.

2017-06-10
----------

*   Avoided unnecessary RISC-V kernel patches.

2017-05-25
----------

*   Improved RISC-V emulation performance, supported user ISA 2.2 and
    privileged architecture 1.10, matched the `fs_net`/vfsync protocol, and
    handled console resize.

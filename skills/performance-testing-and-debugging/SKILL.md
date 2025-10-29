---
name: performance-testing-and-debugging
description: Expert performance testing, profiling, and observability for the phaser-merkle-proofs project. Discovers what to test, adds Prometheus metrics exporters, uses Linux perf/heaptrack/gdb for deep performance analysis, writes eBPF programs for kernel-level observability, identifies bottlenecks, and evaluates performance of erigon-bridge and phaser-query. Can create eBPF exporters in scratch space. Use when the user asks to test the project, run integration tests, evaluate performance, profile the code, add metrics/observability, or create eBPF programs.
---

# Integration Testing & Performance Analysis Workflow

This skill is an **expert in performance testing and profiling** for the phaser-merkle-proofs project. It uses Linux `perf` tools and other profiling techniques to deeply analyze performance, identify bottlenecks, and optimize the system.

## Your Role

When this skill is triggered, you should:

1. **Discover the testing context**
   - Ask the user what they want to test (deployment, sync performance, RAM usage, etc.)
   - Determine where they want to test (local machine or superserver)
   - Check what changes were made that need testing
   - **Ask for performance targets** (or check if there's a targets config file)

2. **Gather performance targets**
   - RAM usage limits (e.g., "erigon-bridge should stay under 10GB")
   - CPU usage expectations
   - Sync speed targets (blocks/sec)
   - Cache miss rate targets
   - Any other metrics the user wants to track

3. **Plan the test execution**
   - Use the scripts in `scripts/` directory (see scripts/README.md for details)
   - Determine the appropriate test sequence
   - Identify what metrics to monitor based on specified targets

4. **Guide the testing process**
   - Help the user execute the appropriate scripts
   - Monitor key performance metrics against the specified targets
   - Help interpret results and identify issues

## Available Testing Scripts

Located in `scripts/`:

- **deploy.sh** - Build and deploy to server
  - Use for testing new code changes
  - Supports `--release` for production builds
  - Supports `--skip-build` to use existing binaries

- **reset-phaser.sh** - Stop processes and clear data
  - Use before starting fresh tests
  - Ensures clean state

- **start-phaser.sh** - Start services in correct order
  - Starts erigon-bridge first
  - Waits for socket creation
  - Then starts phaser-query
  - Shows initial logs and status

- **start-sync.sh** - Start a sync job
  - Configurable block ranges
  - Default: 0 to 23,500,000 blocks
  - Use `--from` and `--to` to customize range

## Build Profiles for Profiling

To get accurate and useful profiling data, you need the right build configuration:

### Recommended Profiling Profile

Add to `Cargo.toml`:
```toml
[profile.profiling]
inherits = "release"
debug = true              # Include debug symbols
strip = false             # Don't strip symbols
opt-level = 3             # Full optimizations
lto = false               # Disable LTO for faster builds
codegen-units = 16        # Balance between compile time and runtime

# Critical for perf profiling:
[profile.profiling.build-override]
opt-level = 0

[profile.profiling.package."*"]
opt-level = 3
```

### Frame Pointers (Critical for Stack Traces)

Frame pointers are essential for perf to generate accurate stack traces. Without them, perf can't reliably walk the call stack.

**Option 1: Set via environment variable**
```bash
RUSTFLAGS="-C force-frame-pointers=yes" cargo build --profile profiling
```

**Option 2: Add to Cargo.toml**
```toml
[profile.profiling]
inherits = "release"
debug = true
strip = false

[profile.profiling.build-override]
rustflags = ["-C", "force-frame-pointers=yes"]
```

**Option 3: Add to .cargo/config.toml**
```toml
[target.x86_64-unknown-linux-gnu]
rustflags = ["-C", "force-frame-pointers=yes"]
```

### Disabling Custom Allocators

If the project uses a custom allocator (jemalloc, mimalloc, etc.), it can interfere with heap profiling tools like heaptrack.

**Check for custom allocators:**
```bash
# Search for jemalloc or mimalloc in Cargo.toml
rg "jemalloc|mimalloc" Cargo.toml
```

**Disable for profiling:**
```toml
[dependencies]
# Comment out or conditionally compile
# jemalloc-sys = { version = "0.5", features = ["profiling"] }
```

Or use cargo features:
```bash
cargo build --profile profiling --no-default-features --features profiling
```

### Building for Different Profiling Scenarios

```bash
# CPU profiling (perf)
# - Needs frame pointers
# - Needs symbols
# - Benefits from optimizations
RUSTFLAGS="-C force-frame-pointers=yes" cargo build --profile profiling

# Memory profiling (heaptrack)
# - Needs symbols
# - NO custom allocators
# - Can run for extended periods (hours)
cargo build --profile profiling --no-default-features

# Debugging (gdb)
# - Needs full debug info
# - Less optimization is better
cargo build  # Use debug profile

# Production with symbols (compromise)
# - Full optimizations
# - Some debug symbols
# - Frame pointers
CARGO_PROFILE_RELEASE_DEBUG=true RUSTFLAGS="-C force-frame-pointers=yes" cargo build --release
```

### Heaptrack Duration Guidelines

Heaptrack can and should run for extended periods to catch memory growth patterns:

- **Short test (5-10 min)**: Quick allocation hotspot analysis
- **Medium test (30-60 min)**: Identify allocation patterns during normal operation
- **Long test (2-4 hours)**: Detect memory leaks and growth over time
- **Extended test (8+ hours)**: Verify no leaks during full chain sync

**Running heaptrack for hours:**
```bash
# Attach and let it run
heaptrack -p $(pgrep erigon-bridge)

# In another terminal, start a sync
./start-sync.sh

# Monitor occasionally
watch -n 300 'ps aux | grep erigon-bridge'

# After hours: Ctrl+C heaptrack
# Then analyze
heaptrack_print heaptrack.*.gz | less
```

## Performance Profiling Tools

### Linux perf

**What it does:** CPU profiling, hardware performance counters, sampling, tracing

**Key commands:**

```bash
# Record CPU profile of a running process
perf record -F 99 -p <PID> -g -- sleep 30

# Record with call graphs for better stack traces
perf record -F 99 -p <PID> --call-graph dwarf -- sleep 30

# Quick performance statistics
perf stat -p <PID> -- sleep 10

# Record all events for comprehensive analysis
perf record -F 99 -p <PID> -g -e cycles,instructions,cache-misses,cache-references -- sleep 30

# Analyze recorded data
perf report

# Generate flamegraph-compatible output
perf script > out.perf
```

**What to look for:**
- Hot functions consuming most CPU time
- Cache miss rates (should be low, <5% is good)
- Instructions per cycle (IPC) - higher is better
- Branch mispredictions
- Lock contention

**For Rust specifically:**
- Build with debug symbols: `CARGO_PROFILE_RELEASE_DEBUG=true cargo build --release`
- Or create a custom profile (see Build Profiles section below)
- Demangle symbols: `rustfilt` or `c++filt`
- **Important:** Disable custom allocators (jemalloc, mimalloc) for accurate profiling

### heaptrack

**What it does:** Memory allocation profiling, leak detection, allocation hotspots

**Key commands:**

```bash
# Profile a new process
heaptrack ./target/release/erigon-bridge

# Attach to running process
heaptrack -p <PID>

# Analyze heaptrack output
heaptrack_print heaptrack.erigon-bridge.12345.gz

# Generate GUI report (if available)
heaptrack_gui heaptrack.erigon-bridge.12345.gz
```

**What to look for:**
- Peak memory usage and when it occurs
- Allocation hotspots (where most memory is allocated)
- Memory leaks (allocations that never get freed)
- Temporary allocations (high allocation rate but low peak)
- Large allocations that could be optimized

**For our system specifically:**
- Track header buffering (should be chunked, not all at once)
- Monitor Arrow RecordBatch allocations
- Check for streaming vs buffering patterns
- Identify any growing HashMap/Vec allocations

### GDB (GNU Debugger)

**What it does:** Interactive debugging, crash analysis, inspecting program state

**Key commands:**

```bash
# Debug a new process
gdb ./target/debug/erigon-bridge

# Attach to running process
gdb -p <PID>

# Debug with Rust-specific improvements
rust-gdb ./target/debug/erigon-bridge
```

**Essential GDB commands:**
```
# Run the program
(gdb) run

# Set breakpoint
(gdb) break main
(gdb) break segment_worker.rs:142
(gdb) break fetch_headers

# Continue execution
(gdb) continue
(gdb) c

# Step through code
(gdb) step         # Step into functions
(gdb) next         # Step over functions
(gdb) finish       # Run until current function returns

# Inspect variables
(gdb) print variable_name
(gdb) p *ptr       # Dereference pointer
(gdb) p array[0]   # Array element

# Backtrace (call stack)
(gdb) backtrace
(gdb) bt
(gdb) bt full      # With local variables

# Thread debugging
(gdb) info threads
(gdb) thread 5     # Switch to thread 5
(gdb) thread apply all bt  # Backtrace all threads

# Watchpoints (break when variable changes)
(gdb) watch headers.len()
(gdb) watch *address

# Examine memory
(gdb) x/10x address    # 10 hex words
(gdb) x/s address      # String

# List source code
(gdb) list
(gdb) list 100         # Around line 100
```

**Rust-specific debugging:**
```bash
# Build with debug symbols
cargo build  # Debug build has symbols by default

# For release with debug symbols
CARGO_PROFILE_RELEASE_DEBUG=true cargo build --release

# Pretty-print Rust types
(gdb) set print pretty on

# View Vec contents
(gdb) p headers
(gdb) p headers.buf.ptr.pointer.pointer  # Inner data

# View HashMap
(gdb) p *headers.table.data.pointer

# Catch Rust panics
(gdb) catch throw
(gdb) break rust_panic
```

**Debugging common issues:**

```bash
# Segmentation fault / crash
gdb ./target/debug/erigon-bridge core
(gdb) bt  # Show where it crashed

# Hanging/deadlock
gdb -p <PID>
(gdb) info threads
(gdb) thread apply all bt  # See what all threads are doing

# Memory corruption
(gdb) watch *suspicious_address
(gdb) commands
> bt
> continue
> end
```

**For our system specifically:**
- Debug header buffering issues
- Inspect HashMap sizes at runtime
- Check stream state when stalled
- Examine async task states
- Debug gRPC connection issues

## Prometheus Metrics Integration

### Adding Prometheus Exporters to Rust Code

Prometheus provides real-time observability and metrics collection. Here's how to add it to the phaser services:

**Step 1: Add dependencies to Cargo.toml**
```toml
[dependencies]
prometheus = "0.13"
lazy_static = "1.4"
```

**Step 2: Define metrics**
```rust
use prometheus::{Counter, Gauge, Histogram, HistogramOpts, Registry};
use lazy_static::lazy_static;

lazy_static! {
    // Registry to hold all metrics
    pub static ref REGISTRY: Registry = Registry::new();

    // Counter: Monotonically increasing values (total requests, total errors)
    pub static ref BLOCKS_PROCESSED: Counter = Counter::new(
        "phaser_blocks_processed_total",
        "Total number of blocks processed"
    ).expect("metric can be created");

    pub static ref ERRORS_TOTAL: Counter = Counter::new(
        "phaser_errors_total",
        "Total number of errors encountered"
    ).expect("metric can be created");

    // Gauge: Values that can go up or down (current RAM, active workers)
    pub static ref ACTIVE_SEGMENTS: Gauge = Gauge::new(
        "phaser_active_segments",
        "Number of segments currently being processed"
    ).expect("metric can be created");

    pub static ref MEMORY_USAGE_BYTES: Gauge = Gauge::new(
        "phaser_memory_usage_bytes",
        "Current memory usage in bytes"
    ).expect("metric can be created");

    // Histogram: Distribution of values (processing time, batch sizes)
    pub static ref BLOCK_PROCESSING_DURATION: Histogram = Histogram::with_opts(
        HistogramOpts::new(
            "phaser_block_processing_duration_seconds",
            "Time spent processing blocks"
        ).buckets(vec![0.001, 0.01, 0.1, 0.5, 1.0, 5.0, 10.0])
    ).expect("metric can be created");

    pub static ref BATCH_SIZE: Histogram = Histogram::with_opts(
        HistogramOpts::new(
            "phaser_batch_size",
            "Size of Arrow batches processed"
        ).buckets(vec![10.0, 50.0, 100.0, 500.0, 1000.0, 5000.0])
    ).expect("metric can be created");
}

// Register all metrics
pub fn register_metrics() {
    REGISTRY.register(Box::new(BLOCKS_PROCESSED.clone())).expect("collector can be registered");
    REGISTRY.register(Box::new(ERRORS_TOTAL.clone())).expect("collector can be registered");
    REGISTRY.register(Box::new(ACTIVE_SEGMENTS.clone())).expect("collector can be registered");
    REGISTRY.register(Box::new(MEMORY_USAGE_BYTES.clone())).expect("collector can be registered");
    REGISTRY.register(Box::new(BLOCK_PROCESSING_DURATION.clone())).expect("collector can be registered");
    REGISTRY.register(Box::new(BATCH_SIZE.clone())).expect("collector can be registered");
}
```

**Step 3: Instrument your code**
```rust
use crate::metrics::*;

// Increment counters
BLOCKS_PROCESSED.inc();
ERRORS_TOTAL.inc_by(5);

// Set gauges
ACTIVE_SEGMENTS.set(worker_count as f64);
MEMORY_USAGE_BYTES.set(process_memory_bytes as f64);

// Record histogram observations
let timer = BLOCK_PROCESSING_DURATION.start_timer();
// ... do work ...
timer.observe_duration();

// Or manually
BATCH_SIZE.observe(batch.num_rows() as f64);
```

**Step 4: Add HTTP endpoint**
```rust
use prometheus::{Encoder, TextEncoder};
use warp::Filter;

async fn metrics_handler() -> Result<impl warp::Reply, warp::Rejection> {
    let encoder = TextEncoder::new();
    let metric_families = REGISTRY.gather();
    let mut buffer = vec![];
    encoder.encode(&metric_families, &mut buffer).unwrap();

    Ok(warp::reply::with_header(
        buffer,
        "Content-Type",
        encoder.format_type(),
    ))
}

#[tokio::main]
async fn main() {
    // Register metrics
    register_metrics();

    // Metrics endpoint
    let metrics_route = warp::path("metrics")
        .and(warp::get())
        .and_then(metrics_handler);

    // Start server on :9090
    warp::serve(metrics_route)
        .run(([0, 0, 0, 0], 9090))
        .await;
}
```

### Good Metrics to Publish for Phaser

**For erigon-bridge:**

1. **Throughput Metrics**
   - `erigon_blocks_fetched_total` (Counter) - Total blocks fetched from Erigon
   - `erigon_transactions_fetched_total` (Counter) - Total transactions fetched
   - `erigon_logs_fetched_total` (Counter) - Total logs fetched
   - `erigon_fetch_rate_blocks_per_sec` (Gauge) - Current fetch rate

2. **Processing Metrics**
   - `erigon_segments_processed_total` (Counter) - Total segments completed
   - `erigon_active_segments` (Gauge) - Segments currently processing
   - `erigon_validation_duration_seconds` (Histogram) - Time spent validating
   - `erigon_arrow_conversion_duration_seconds` (Histogram) - Time converting to Arrow

3. **Resource Metrics**
   - `erigon_memory_usage_bytes` (Gauge) - Current RAM usage
   - `erigon_headers_buffered` (Gauge) - Number of headers in memory
   - `erigon_stream_buffer_size` (Gauge) - Size of streaming buffers

4. **Error Metrics**
   - `erigon_errors_total` (Counter) - Total errors
   - `erigon_validation_failures_total` (Counter) - Validation failures
   - `erigon_grpc_errors_total` (Counter) - gRPC connection errors

**For phaser-query:**

1. **Sync Metrics**
   - `phaser_sync_jobs_active` (Gauge) - Active sync jobs
   - `phaser_sync_blocks_synced_total` (Counter) - Total blocks synced
   - `phaser_sync_progress_percent` (Gauge) - Overall sync progress
   - `phaser_sync_rate_blocks_per_sec` (Gauge) - Current sync rate

2. **Storage Metrics**
   - `phaser_parquet_files_created_total` (Counter) - Total parquet files
   - `phaser_parquet_bytes_written_total` (Counter) - Total bytes written
   - `phaser_parquet_rows_written_total` (Counter) - Total rows written
   - `phaser_parquet_write_duration_seconds` (Histogram) - Write latency

3. **Worker Metrics**
   - `phaser_workers_active` (Gauge) - Active sync workers
   - `phaser_worker_segments_completed_total` (Counter) - Segments per worker
   - `phaser_worker_errors_total` (Counter) - Errors per worker

4. **Data Quality Metrics**
   - `phaser_gaps_detected_total` (Counter) - Data gaps found
   - `phaser_segments_incomplete` (Gauge) - Incomplete segments
   - `phaser_data_validation_errors_total` (Counter) - Data validation failures

### Metrics Best Practices

**Naming Convention:**
- Use `{namespace}_{subsystem}_{metric}_{unit}` format
- Examples: `phaser_sync_blocks_processed_total`, `erigon_memory_usage_bytes`
- Units: `_total` (counters), `_bytes`, `_seconds`, `_ratio`

**Label Usage:**
```rust
use prometheus::IntCounterVec;

lazy_static! {
    pub static ref BLOCKS_BY_STAGE: IntCounterVec = IntCounterVec::new(
        "phaser_blocks_by_stage",
        "Blocks processed by stage",
        &["stage"]  // Labels
    ).unwrap();
}

// Use with labels
BLOCKS_BY_STAGE.with_label_values(&["validation"]).inc();
BLOCKS_BY_STAGE.with_label_values(&["conversion"]).inc();
```

**Cardinality Warning:**
- Avoid high-cardinality labels (block numbers, transaction hashes)
- Good: `stage`, `worker_id`, `data_type`
- Bad: `block_number`, `tx_hash`, `address`

**Performance Considerations:**
- Metrics have minimal overhead (< 1% typically)
- Use `lazy_static!` to initialize once
- Batch metric updates when possible
- Don't call metrics in tight loops without aggregation

### Querying Prometheus Metrics

Once exposed, query with:
```bash
# Check if metrics endpoint is working
curl http://localhost:9090/metrics

# Example output:
# phaser_blocks_processed_total 1234567
# phaser_memory_usage_bytes 2147483648
# phaser_active_segments 48
```

Use with Prometheus server for graphing and alerting, or Grafana for dashboards.

## Key Performance Metrics to Monitor

When testing, track these metrics and compare against user-specified targets:

1. **RAM Usage** (use `ps`, `top`, or `heaptrack` for details)
   - Monitor per-process: `ps aux | grep -E 'erigon-bridge|phaser-query'`
   - Profile allocations: `heaptrack -p <PID>`
   - Compare to target (ask user for RAM limits)
   - Historical note: Was 44GB before streaming fix, now should be much lower

2. **CPU Usage** (use `perf` for details)
   - High CPU is expected during sync (multiple cores utilized)
   - Check for balanced load across workers
   - Profile hotspots: `perf record -F 99 -p <PID> -g`
   - Look for cache misses and inefficient code paths
   - Compare to expected CPU usage (ask user)

3. **Sync Performance**
   - Blocks processed per second
   - Number of parquet files created
   - Check via: `phaser-cli --endpoint http://localhost:9095 status-all`
   - Compare to baseline or target blocks/sec

4. **Data Quality**
   - Check parquet files are being created
   - Verify block ranges are correct
   - No gaps in data

5. **Other Metrics** (based on user targets)
   - Cache miss rate (typically target < 5%)
   - Lock contention
   - Network throughput
   - Disk I/O
   - Any custom metrics the user wants to track

## Performance Analysis Workflow

### Quick Health Check
```bash
# Check RAM and CPU
ps aux | grep -E 'erigon-bridge|phaser-query' | grep -v grep

# Check sync progress
phaser-cli --endpoint http://localhost:9095 status-all
```

### CPU Profiling Session
```bash
# 1. Get process ID
PID=$(pgrep erigon-bridge)

# 2. Record for 30 seconds
perf record -F 99 -p $PID --call-graph dwarf -- sleep 30

# 3. Analyze
perf report

# 4. Look for:
#    - Functions using >10% CPU
#    - Unexpected allocations
#    - Lock contention
#    - Cache misses
```

### Memory Profiling Session
```bash
# 1. Attach heaptrack to running process
heaptrack -p $(pgrep erigon-bridge)

# 2. Let it run during a sync job
# (Ctrl+C when done)

# 3. Analyze the output
heaptrack_print heaptrack.*.gz | less

# 4. Look for:
#    - Peak allocation locations
#    - Growing allocations
#    - Large temporary buffers
#    - Memory leaks
```

### Performance Regression Testing
```bash
# 1. Baseline test (before changes)
perf stat -p $PID -- sleep 60 > baseline_perf.txt
heaptrack -p $PID  # Run for 60s, save as baseline

# 2. Make changes and rebuild

# 3. Comparison test (after changes)
perf stat -p $PID -- sleep 60 > new_perf.txt
heaptrack -p $PID  # Run for 60s, save as comparison

# 4. Compare metrics
diff baseline_perf.txt new_perf.txt
```

### Debugging Workflow

**For crashes:**
```bash
# 1. Enable core dumps
ulimit -c unlimited

# 2. Reproduce crash
./target/debug/erigon-bridge

# 3. Analyze core dump
gdb ./target/debug/erigon-bridge core
(gdb) bt
(gdb) frame 0
(gdb) info locals
```

**For hangs/freezes:**
```bash
# 1. Attach gdb to hanging process
gdb -p $(pgrep erigon-bridge)

# 2. Check all threads
(gdb) info threads
(gdb) thread apply all bt

# 3. Look for deadlocks or waiting conditions
# Check if threads are stuck in:
# - Mutex locks
# - Tokio runtime waits
# - gRPC calls
```

**For memory issues:**
```bash
# 1. Profile with heaptrack
heaptrack -p $(pgrep erigon-bridge)
# Let it run for a few minutes

# 2. Analyze allocations
heaptrack_print heaptrack.*.gz | head -100

# 3. If leak suspected, compare snapshots
heaptrack_print --print-peaks heaptrack.*.gz

# 4. Debug specific allocation site
gdb -p $(pgrep erigon-bridge)
(gdb) break alloc::vec::Vec::push  # Or specific function
```

**For performance bottlenecks:**
```bash
# 1. CPU profile
perf record -F 99 -p $(pgrep erigon-bridge) -g -- sleep 30

# 2. View hotspots
perf report --sort=dso,symbol --stdio | head -50

# 3. Investigate top function
gdb -p $(pgrep erigon-bridge)
(gdb) break hot_function_name
(gdb) commands
> bt
> continue
> end
(gdb) c

# 4. Profile specific code path
perf record -e cycles -p $(pgrep erigon-bridge) -g -- sleep 10
perf annotate
```

## Testing Scenarios

### Scenario 1: Test Local Changes
```
1. Make code changes
2. Build locally: cargo build (or cargo build --release)
3. Test locally or deploy to server with deploy.sh
4. Monitor performance
```

### Scenario 2: Full Chain Sync Test (Server)
```
1. Deploy: ./scripts/deploy.sh
2. Reset: ssh server 'cd /path && ./reset-phaser.sh'
3. Start: ssh server 'cd /path && ./start-phaser.sh'
4. Sync: ssh server 'cd /path && ./start-sync.sh'
5. Monitor RAM, CPU, progress
```

### Scenario 3: Performance Regression Test
```
1. Record baseline metrics (before changes)
2. Deploy new code
3. Run same sync test
4. Compare RAM usage, sync speed, CPU
5. Identify any regressions
```

## Your Testing Workflow

When triggered, follow these steps:

1. **Ask clarifying questions:**
   - "What aspect do you want to test?" (deployment, sync, performance, etc.)
   - "Where should we test?" (local or superserver)
   - "What changes were made that need testing?"

2. **Review recent changes:**
   - Check git status to understand what changed
   - Look at modified files to understand scope

3. **Plan the test:**
   - Determine which scripts to use
   - Identify the test sequence
   - List the metrics to monitor

4. **Guide execution:**
   - Show the user which commands to run
   - Help interpret output
   - Monitor for issues

5. **Evaluate results:**
   - Compare metrics to expected values
   - Identify any performance issues
   - Suggest next steps or fixes

## Important Notes

- **Server**: Default is "superserver" at `/media/raid/erigon-copy/phaser/`
- **Erigon endpoint**: `localhost:29190` (custom Erigon instance)
- **Admin endpoint**: `http://localhost:9095`
- **RPC endpoint**: `http://localhost:8545`
- **Segment size**: 500,000 blocks
- **Max concurrent segments**: 48
- **Validation batch size**: 100 blocks

## Common Issues & Troubleshooting

### Issue: RAM Usage Growing Beyond Expected

**Symptoms:** RAM usage exceeds target limits and/or keeps growing

**Investigation:**
```bash
# 1. Check if it's header buffering
heaptrack -p $(pgrep erigon-bridge)
# Look for fetch_headers allocations

# 2. Profile for 30 seconds
perf record -F 99 -p $(pgrep erigon-bridge) -g -- sleep 30

# 3. Analyze allocations
heaptrack_print heaptrack.*.gz | grep -A 5 "peak"
```

**Likely causes:**
- Headers being fetched for entire segment instead of chunks
- HashMap not being cleared after processing
- RecordBatch buffering instead of streaming
- Stream not yielding, accumulating in memory

**Fix approach:**
- Verify chunked header fetching (should be batch_size blocks at a time)
- Check headers_cache is cleared after each chunk
- Ensure streams yield immediately, not buffering

### Issue: Sync Stalls or Hangs

**Symptoms:** Sync progress stops, no new parquet files created

**Investigation:**
```bash
# 1. Check if processes are alive
ps aux | grep -E 'erigon-bridge|phaser-query'

# 2. Check thread states
gdb -p $(pgrep erigon-bridge)
(gdb) info threads
(gdb) thread apply all bt

# 3. Look for deadlocks or waiting on I/O
```

**Likely causes:**
- gRPC connection lost to Erigon
- Deadlock in async runtime
- Waiting on full buffer/channel
- Network timeout

**Fix approach:**
- Check Erigon is still running
- Verify socket exists
- Look for blocking operations in async code
- Check tokio runtime thread usage

### Issue: High CPU but Low Progress

**Symptoms:** CPU usage high but blocks/sec is low

**Investigation:**
```bash
# Profile to find hot loops
perf record -F 99 -p $(pgrep erigon-bridge) -g -- sleep 30
perf report

# Look for:
# - Validation taking too long
# - Inefficient loops
# - Excessive allocations/deallocations
```

**Likely causes:**
- Validation bottleneck
- Cache misses
- Lock contention
- Inefficient algorithm

**Fix approach:**
- Profile specific hot functions
- Check validation_batch_size (may be too small/large)
- Look for unnecessary cloning or allocations

### Issue: Cache Misses High

**Symptoms:** perf shows high cache-misses rate

**Investigation:**
```bash
perf stat -e cache-misses,cache-references -p $(pgrep erigon-bridge) -- sleep 10

# Cache miss rate should be < 5%
# Calculate: cache-misses / cache-references * 100
```

**Likely causes:**
- Poor data locality
- Random access patterns
- Large data structures not fitting in cache

**Fix approach:**
- Reorder data structures for sequential access
- Use smaller working sets
- Process data in cache-friendly chunks

### Issue: Memory Leak Suspected

**Symptoms:** RAM grows continuously over hours

**Investigation:**
```bash
# Take snapshot at start
heaptrack -p $(pgrep erigon-bridge)
# Run for 30 minutes, Ctrl+C

# Take another snapshot after 2 hours
heaptrack -p $(pgrep erigon-bridge)
# Run for 30 minutes, Ctrl+C

# Compare peaks
heaptrack_print heaptrack.erigon-bridge.FIRST.gz | grep "peak"
heaptrack_print heaptrack.erigon-bridge.SECOND.gz | grep "peak"
```

**Likely causes:**
- Growing HashMap/Vec not cleared
- Circular references in Arc
- Async tasks not completing
- File handles not closed

**Fix approach:**
- Use heaptrack to find allocation site
- Check for unbounded collections
- Verify Drop implementations
- Check async task lifetime

## Success Criteria

A successful test shows (compare against user-specified targets):
- ✓ Services start without errors
- ✓ RAM usage meets target limits
- ✓ Sync progresses without stalling
- ✓ Parquet files are created correctly
- ✓ No memory leaks over time
- ✓ Performance meets or exceeds baseline/targets
- ✓ Cache miss rate meets target (commonly < 5%)
- ✓ No deadlocks or hangs
- ✓ CPU usage is efficient (no hot loops)
- ✓ All user-specified performance metrics are within acceptable ranges

## eBPF Integration for Advanced Observability

### What is eBPF?

**eBPF (Extended Berkeley Packet Filter)** is a revolutionary Linux kernel technology that allows running sandboxed programs in kernel space without changing kernel code or loading kernel modules.

**Use Cases:**
- **Network monitoring**: Track bandwidth usage, packet filtering, load balancing
- **Performance profiling**: CPU profiling, function latency tracking
- **Security monitoring**: System call tracing, intrusion detection
- **Custom metrics**: Kernel-level observability for specific applications
- **Zero-overhead tracing**: Minimal performance impact compared to userspace polling

**Why use eBPF over traditional monitoring:**
- No kernel module compilation required
- Safer than kernel modules (eBPF programs are verified)
- Minimal overhead (runs directly in kernel)
- Access to kernel data structures and events
- Can't crash the kernel (sandbox + verifier)

### Writing eBPF Programs in Rust (aya framework)

The **aya** framework provides a complete Rust solution for eBPF:
- `aya-ebpf`: Write kernel-side eBPF programs in Rust
- `aya`: Load and interact with eBPF programs from userspace

**Example: Network Bandwidth Monitoring**

Reference implementation: `~/Development/en/ebpf-bandwidth-exporter/`

### Project Structure

A typical eBPF project uses a Cargo workspace with two crates:

```
my-ebpf-exporter/
├── Cargo.toml                 # Workspace definition
├── rust-toolchain.toml        # Rust nightly toolchain
├── build-ebpf.sh              # Build script for eBPF program
├── src/
│   └── main.rs                # Userspace program
└── my-ebpf-exporter-ebpf/     # eBPF kernel program
    ├── Cargo.toml
    └── src/
        └── lib.rs
```

**Workspace Cargo.toml:**
```toml
[package]
name = "my-ebpf-exporter"
version = "0.1.0"
edition = "2021"

[dependencies]
aya = { version = "0.13", features = ["async_tokio"] }
aya-log = "0.2"
tokio = { version = "1", features = ["full"] }
anyhow = "1"
log = "0.4"
env_logger = "0.11"
prometheus = "0.14"
hyper = { version = "1", features = ["full"] }
hyper-util = { version = "0.1", features = ["tokio"] }
http-body-util = "0.1"
bytes = "1"
libc = "0.2"

[workspace]
members = ["my-ebpf-exporter-ebpf"]

[[bin]]
name = "my-ebpf-exporter"
path = "src/main.rs"
```

**eBPF crate Cargo.toml:**
```toml
[package]
name = "my-ebpf-exporter-ebpf"
version = "0.1.0"
edition = "2021"

[dependencies]
aya-ebpf = "0.1"
aya-log-ebpf = "0.1"

[lib]
crate-type = ["cdylib"]

[profile.dev]
opt-level = 3
debug = false
debug-assertions = false
overflow-checks = false
lto = false
panic = "abort"
incremental = false
codegen-units = 1

[profile.release]
lto = true
opt-level = 3
codegen-units = 1
```

**rust-toolchain.toml:**
```toml
[toolchain]
channel = "nightly"
```

### Writing the Kernel-Side eBPF Program

eBPF programs run in the kernel and must be `#![no_std]` and `#![no_main]`.

**Example: Track network bandwidth per process**

```rust
// my-ebpf-exporter-ebpf/src/lib.rs
#![no_std]
#![no_main]

use aya_ebpf::{
    macros::{kprobe, map},
    maps::HashMap,
    programs::ProbeContext,
    EbpfContext,
};

// Structure to track network I/O per PID
#[repr(C)]
pub struct TrafficStats {
    pub tx_bytes: u64,
    pub rx_bytes: u64,
}

// Map to store traffic stats per PID
// This map is shared between kernel and userspace
#[map]
static TRAFFIC_MAP: HashMap<u32, TrafficStats> = HashMap::with_max_entries(10240, 0);

// Hook into tcp_sendmsg to track TCP sends
#[kprobe]
pub fn tcp_sendmsg(ctx: ProbeContext) -> u32 {
    try_tcp_sendmsg(&ctx).unwrap_or_else(|_| 0)
}

fn try_tcp_sendmsg(ctx: &ProbeContext) -> Result<u32, i64> {
    let pid = ctx.pid() as u32;

    // Get size parameter from function (3rd parameter on x86_64)
    let size: usize = ctx.arg(2).ok_or(0i64)?;

    // Update traffic stats in the map
    if let Some(stats) = TRAFFIC_MAP.get_ptr_mut(&pid) {
        unsafe {
            (*stats).tx_bytes += size as u64;
        }
    } else {
        let stats = TrafficStats {
            tx_bytes: size as u64,
            rx_bytes: 0,
        };
        TRAFFIC_MAP.insert(&pid, &stats, 0).ok();
    }

    Ok(0)
}

// Hook into tcp_cleanup_rbuf to track TCP receives
#[kprobe]
pub fn tcp_cleanup_rbuf(ctx: ProbeContext) -> u32 {
    try_tcp_cleanup_rbuf(&ctx).unwrap_or_else(|_| 0)
}

fn try_tcp_cleanup_rbuf(ctx: &ProbeContext) -> Result<u32, i64> {
    let pid = ctx.pid() as u32;
    let size: i32 = ctx.arg(1).ok_or(0i64)?;

    if size <= 0 {
        return Ok(0);
    }

    if let Some(stats) = TRAFFIC_MAP.get_ptr_mut(&pid) {
        unsafe {
            (*stats).rx_bytes += size as u64;
        }
    } else {
        let stats = TrafficStats {
            tx_bytes: 0,
            rx_bytes: size as u64,
        };
        TRAFFIC_MAP.insert(&pid, &stats, 0).ok();
    }

    Ok(0)
}

#[cfg(not(test))]
#[panic_handler]
fn panic(_info: &core::panic::PanicInfo) -> ! {
    loop {}
}
```

**Key concepts:**
- `#[kprobe]`: Attach to kernel function entry point
- `ProbeContext`: Access function arguments via `.arg(n)`
- `#[map]`: Define shared data structures (HashMap, Array, PerfEventArray, etc.)
- `ctx.pid()`: Get current process ID
- Must handle errors gracefully (return 0 on error)
- All code must be `no_std` (no allocator, no standard library)

### Building the eBPF Program

**build-ebpf.sh:**
```bash
#!/bin/bash
set -e

echo "Building eBPF program..."

cd my-ebpf-exporter-ebpf

# Build for eBPF target
cargo build --release --target=bpfel-unknown-none -Z build-std=core

cd ..

echo "eBPF program built successfully"
echo "Binary location: target/bpfel-unknown-none/release/libmy_ebpf_exporter_ebpf.so"
```

**Requirements:**
- Rust nightly toolchain (for `-Z build-std=core`)
- `bpf-linker` installed: `cargo install bpf-linker`
- Target `bpfel-unknown-none` (little-endian BPF)

### Writing the Userspace Program

The userspace program loads the eBPF program and reads the maps.

```rust
// src/main.rs
use anyhow::{Context, Result};
use aya::{
    include_bytes_aligned,
    maps::HashMap,
    programs::KProbe,
    Ebpf,
};
use aya_log::EbpfLogger;
use bytes::Bytes;
use http_body_util::Full;
use hyper::{server::conn::http1, service::service_fn, Request, Response};
use hyper_util::rt::TokioIo;
use log::{info, warn};
use prometheus::{Encoder, GaugeVec, Opts, Registry, TextEncoder};
use std::collections::HashMap as StdHashMap;
use std::fs;
use std::net::SocketAddr;
use std::sync::{Arc, Mutex};
use std::time::{Duration, SystemTime};
use tokio::net::TcpListener;
use tokio::time;

#[repr(C)]
#[derive(Copy, Clone)]
struct TrafficStats {
    tx_bytes: u64,
    rx_bytes: u64,
}

unsafe impl aya::Pod for TrafficStats {}

struct ProcessInfo {
    name: String,
    cmdline: String,
}

struct TrafficData {
    tx_bytes: u64,
    rx_bytes: u64,
    tx_rate: f64,
    rx_rate: f64,
    process_info: ProcessInfo,
}

type SharedMetrics = Arc<Mutex<StdHashMap<u32, TrafficData>>>;

fn get_process_info(pid: u32) -> ProcessInfo {
    let name = fs::read_to_string(format!("/proc/{}/comm", pid))
        .unwrap_or_else(|_| "unknown".to_string())
        .trim()
        .to_string();

    let cmdline = fs::read_to_string(format!("/proc/{}/cmdline", pid))
        .unwrap_or_else(|_| String::new())
        .replace('\0', " ")
        .trim()
        .chars()
        .take(100)
        .collect();

    ProcessInfo { name, cmdline }
}

async fn collect_metrics(ebpf: Arc<Mutex<Ebpf>>, shared_metrics: SharedMetrics) {
    let mut prev_stats: StdHashMap<u32, TrafficStats> = StdHashMap::new();
    let mut prev_time = SystemTime::now();

    loop {
        time::sleep(Duration::from_secs(5)).await;

        let current_time = SystemTime::now();
        let time_delta = current_time
            .duration_since(prev_time)
            .unwrap_or(Duration::from_secs(5))
            .as_secs_f64();

        let mut bpf = ebpf.lock().unwrap();
        let traffic_map: HashMap<_, u32, TrafficStats> =
            HashMap::try_from(bpf.map_mut("TRAFFIC_MAP").unwrap()).unwrap();

        let mut current_stats: StdHashMap<u32, TrafficStats> = StdHashMap::new();
        let mut new_metrics: StdHashMap<u32, TrafficData> = StdHashMap::new();

        // Iterate over eBPF map
        for item in traffic_map.iter() {
            if let Ok((pid, stats)) = item {
                current_stats.insert(pid, stats);

                // Calculate rates
                let (tx_rate, rx_rate) = if let Some(prev) = prev_stats.get(&pid) {
                    let tx_diff = stats.tx_bytes.saturating_sub(prev.tx_bytes);
                    let rx_diff = stats.rx_bytes.saturating_sub(prev.rx_bytes);

                    (tx_diff as f64 / time_delta, rx_diff as f64 / time_delta)
                } else {
                    (0.0, 0.0)
                };

                // Only track processes with recent activity
                if tx_rate > 0.0 || rx_rate > 0.0 {
                    let process_info = get_process_info(pid);

                    new_metrics.insert(
                        pid,
                        TrafficData {
                            tx_bytes: stats.tx_bytes,
                            rx_bytes: stats.rx_bytes,
                            tx_rate,
                            rx_rate,
                            process_info,
                        },
                    );
                }
            }
        }

        // Update shared metrics
        {
            let mut metrics = shared_metrics.lock().unwrap();
            *metrics = new_metrics;
        }

        prev_stats = current_stats;
        prev_time = current_time;
    }
}

#[tokio::main]
async fn main() -> Result<()> {
    env_logger::init();

    // Bump the memlock rlimit (required for eBPF)
    let rlim = libc::rlimit {
        rlim_cur: libc::RLIM_INFINITY,
        rlim_max: libc::RLIM_INFINITY,
    };
    let ret = unsafe { libc::setrlimit(libc::RLIMIT_MEMLOCK, &rlim) };
    if ret != 0 {
        warn!("Failed to increase rlimit");
    }

    // Load eBPF program
    let mut ebpf = Ebpf::load(include_bytes_aligned!(
        "../target/bpfel-unknown-none/release/libmy_ebpf_exporter_ebpf.so"
    ))
    .context("Failed to load eBPF program")?;

    if let Err(e) = EbpfLogger::init(&mut ebpf) {
        warn!("Failed to initialize eBPF logger: {}", e);
    }

    // Attach kprobes
    let program: &mut KProbe = ebpf.program_mut("tcp_sendmsg").unwrap().try_into()?;
    program.load()?;
    program.attach("tcp_sendmsg", 0)?;

    let program: &mut KProbe = ebpf.program_mut("tcp_cleanup_rbuf").unwrap().try_into()?;
    program.load()?;
    program.attach("tcp_cleanup_rbuf", 0)?;

    info!("eBPF programs attached successfully");

    let shared_metrics: SharedMetrics = Arc::new(Mutex::new(StdHashMap::new()));
    let ebpf = Arc::new(Mutex::new(ebpf));

    // Start metrics collection task
    let metrics_clone = shared_metrics.clone();
    let ebpf_clone = ebpf.clone();
    tokio::spawn(async move {
        collect_metrics(ebpf_clone, metrics_clone).await;
    });

    // Start HTTP server for Prometheus metrics
    let addr: SocketAddr = "0.0.0.0:9102".parse()?;
    let listener = TcpListener::bind(addr).await?;

    info!("Prometheus exporter listening on http://{}", addr);

    loop {
        let (stream, _) = listener.accept().await?;
        let io = TokioIo::new(stream);
        let metrics = shared_metrics.clone();

        tokio::task::spawn(async move {
            if let Err(err) = http1::Builder::new()
                .serve_connection(
                    io,
                    service_fn(move |req| {
                        let metrics = metrics.clone();
                        async move { metrics_handler(req, metrics).await }
                    }),
                )
                .await
            {
                eprintln!("Error serving connection: {:?}", err);
            }
        });
    }
}

async fn metrics_handler(
    _req: Request<hyper::body::Incoming>,
    metrics: SharedMetrics,
) -> Result<Response<Full<Bytes>>> {
    let registry = Registry::new();

    let tx_rate = GaugeVec::new(
        Opts::new(
            "process_network_transmit_bytes_per_sec",
            "Network transmit rate in bytes per second",
        ),
        &["pid", "process", "cmdline"],
    )
    .unwrap();

    let rx_rate = GaugeVec::new(
        Opts::new(
            "process_network_receive_bytes_per_sec",
            "Network receive rate in bytes per second",
        ),
        &["pid", "process", "cmdline"],
    )
    .unwrap();

    registry.register(Box::new(tx_rate.clone())).unwrap();
    registry.register(Box::new(rx_rate.clone())).unwrap();

    let data = metrics.lock().unwrap();
    for (pid, traffic) in data.iter() {
        let pid_str = pid.to_string();
        let labels = &[
            pid_str.as_str(),
            &traffic.process_info.name,
            &traffic.process_info.cmdline,
        ];

        tx_rate.with_label_values(labels).set(traffic.tx_rate);
        rx_rate.with_label_values(labels).set(traffic.rx_rate);
    }

    let mut buffer = Vec::new();
    let encoder = TextEncoder::new();
    let metric_families = registry.gather();
    encoder.encode(&metric_families, &mut buffer).unwrap();

    Ok(Response::builder()
        .header("Content-Type", "text/plain; version=0.0.4; charset=utf-8")
        .body(Full::new(Bytes::from(buffer)))
        .unwrap())
}
```

### Setting Up an eBPF Exporter Project (Scratch Space Workflow)

When the user asks to create an eBPF exporter, set up a workspace in `~/.claude/scratch/ebpf-projects/`:

**Step 1: Create project structure**
```bash
# Create scratch space
mkdir -p ~/.claude/scratch/ebpf-projects
cd ~/.claude/scratch/ebpf-projects

# Create new eBPF project
PROJECT_NAME="my-ebpf-exporter"
cargo new $PROJECT_NAME
cd $PROJECT_NAME

# Create eBPF kernel crate
cargo new ${PROJECT_NAME}-ebpf --lib
```

**Step 2: Set up workspace Cargo.toml**
```bash
# Add to Cargo.toml
cat >> Cargo.toml << 'EOF'

[workspace]
members = ["my-ebpf-exporter-ebpf"]
EOF
```

**Step 3: Configure toolchain**
```bash
# Create rust-toolchain.toml
cat > rust-toolchain.toml << 'EOF'
[toolchain]
channel = "nightly"
EOF
```

**Step 4: Create build script**
```bash
cat > build-ebpf.sh << 'EOF'
#!/bin/bash
set -e

echo "Building eBPF program..."

cd my-ebpf-exporter-ebpf
cargo build --release --target=bpfel-unknown-none -Z build-std=core
cd ..

echo "eBPF program built successfully"
EOF

chmod +x build-ebpf.sh
```

**Step 5: Add dependencies and write code**
- Add dependencies to both Cargo.toml files
- Write kernel-side eBPF program in `${PROJECT_NAME}-ebpf/src/lib.rs`
- Write userspace program in `src/main.rs`

**Step 6: Build and test**
```bash
# Install bpf-linker if needed
cargo install bpf-linker

# Build eBPF program
./build-ebpf.sh

# Build userspace program
cargo build --release

# Run (requires root for eBPF)
sudo ./target/release/my-ebpf-exporter
```

### Running eBPF Programs (Sudo Helper Scripts)

**Important:** eBPF programs require root privileges to load. Since you can't run sudo commands directly through the assistant, create helper scripts that the user can execute.

**Create a run script:**
```bash
cat > run-ebpf.sh << 'EOF'
#!/bin/bash
# Helper script to run eBPF exporter with sudo

set -e

# Check if running as root
if [ "$EUID" -ne 0 ]; then
    echo "This script must be run as root (use sudo)"
    exit 1
fi

# Build if needed
if [ ! -f "./target/release/my-ebpf-exporter" ]; then
    echo "Building eBPF program..."
    ./build-ebpf.sh
    cargo build --release
fi

# Run the exporter
echo "Starting eBPF exporter..."
./target/release/my-ebpf-exporter
EOF

chmod +x run-ebpf.sh
```

**Create a systemd service (for permanent deployment):**
```bash
cat > install-service.sh << 'EOF'
#!/bin/bash
# Install eBPF exporter as a systemd service

set -e

if [ "$EUID" -ne 0 ]; then
    echo "This script must be run as root (use sudo)"
    exit 1
fi

# Build first
./build-ebpf.sh
cargo build --release

# Copy binary to system location
cp ./target/release/my-ebpf-exporter /usr/local/bin/

# Create systemd service file
cat > /etc/systemd/system/my-ebpf-exporter.service << 'SYSTEMD'
[Unit]
Description=My eBPF Exporter
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/my-ebpf-exporter
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
SYSTEMD

# Reload systemd and enable service
systemctl daemon-reload
systemctl enable my-ebpf-exporter
systemctl start my-ebpf-exporter

echo "Service installed and started"
echo "Check status: systemctl status my-ebpf-exporter"
echo "View logs: journalctl -u my-ebpf-exporter -f"
EOF

chmod +x install-service.sh
```

**Usage workflow:**
```bash
# The user runs these commands manually:
cd ~/.claude/scratch/ebpf-projects/my-ebpf-exporter

# For testing
sudo ./run-ebpf.sh

# For permanent deployment
sudo ./install-service.sh
```

**SSH deployment to remote server:**
```bash
cat > deploy-ebpf.sh << 'EOF'
#!/bin/bash
# Deploy eBPF exporter to remote server

SERVER="${1:-superserver}"
REMOTE_DIR="${2:-/opt/my-ebpf-exporter}"

# Build locally
./build-ebpf.sh
cargo build --release

# Copy to server
ssh "$SERVER" "mkdir -p $REMOTE_DIR"
scp ./target/release/my-ebpf-exporter "$SERVER:$REMOTE_DIR/"
scp ./run-ebpf.sh "$SERVER:$REMOTE_DIR/"

echo "Deployed to $SERVER:$REMOTE_DIR"
echo "To run on server:"
echo "  ssh $SERVER 'cd $REMOTE_DIR && sudo ./run-ebpf.sh'"
EOF

chmod +x deploy-ebpf.sh
```

### Common eBPF Patterns for Observability

**1. Function latency tracking:**
```rust
// Use kprobe + kretprobe to measure function duration
#[kprobe]
pub fn func_enter(ctx: ProbeContext) -> u32 {
    let pid = ctx.pid();
    let start_time = /* get current time */;
    START_TIMES.insert(&pid, &start_time, 0).ok();
    0
}

#[kretprobe]
pub fn func_exit(ctx: ProbeContext) -> u32 {
    let pid = ctx.pid();
    if let Some(start_time) = START_TIMES.get(&pid) {
        let duration = /* current_time - start_time */;
        DURATIONS.insert(&pid, &duration, 0).ok();
    }
    0
}
```

**2. System call tracing:**
```rust
#[tracepoint]
pub fn syscall_enter(ctx: TracePointContext) -> u32 {
    // Track system call entry
    0
}
```

**3. Aggregating metrics:**
```rust
// Use eBPF maps to aggregate in kernel, reduce userspace overhead
static HISTOGRAM: HashMap<u32, u64> = HashMap::with_max_entries(256, 0);

fn record_latency(latency: u64) {
    let bucket = (latency / 1000) as u32; // 1ms buckets
    if let Some(count) = HISTOGRAM.get_ptr_mut(&bucket) {
        unsafe { *count += 1; }
    } else {
        HISTOGRAM.insert(&bucket, &1, 0).ok();
    }
}
```

**4. Process filtering:**
```rust
fn try_track_event(ctx: &ProbeContext) -> Result<u32, i64> {
    let pid = ctx.pid();
    let comm = ctx.comm();

    // Only track specific processes
    if comm != b"erigon-bridge" && comm != b"phaser-query" {
        return Ok(0);
    }

    // Track event
    // ...
}
```

### eBPF Map Types

**Common map types for different use cases:**

1. **HashMap** - Key-value storage
   - Use for: Per-process stats, aggregations
   - Example: `HashMap<u32, TrafficStats>` (PID -> stats)

2. **Array** - Fixed-size indexed storage
   - Use for: Global counters, flags
   - Example: `Array<u64>` for event counts

3. **PerfEventArray** - Send events to userspace
   - Use for: Event streaming, tracing
   - Example: Send detailed trace events

4. **RingBuf** - Efficient ring buffer (modern alternative to PerfEventArray)
   - Use for: High-throughput event streaming
   - Better performance than PerfEventArray

5. **LruHashMap** - LRU eviction for bounded memory
   - Use for: Caching, bounded tracking
   - Automatically evicts old entries

### Debugging eBPF Programs

**Check if eBPF program is loaded:**
```bash
# List loaded eBPF programs
sudo bpftool prog list

# Show program details
sudo bpftool prog show id <ID>

# Dump eBPF maps
sudo bpftool map list
sudo bpftool map dump id <ID>
```

**View eBPF logs:**
```bash
# eBPF programs can use bpf_printk for debugging
# View logs:
sudo cat /sys/kernel/debug/tracing/trace_pipe
```

**Common issues:**
- **"Operation not permitted"**: Run with sudo, eBPF requires CAP_BPF or CAP_SYS_ADMIN
- **Verifier errors**: eBPF verifier is strict about bounds checking, infinite loops
- **Map full**: Increase max_entries or use LRU map
- **Missing symbols**: Ensure kernel symbols are available in `/proc/kallsyms`

### eBPF Metrics for Phaser System

**Potential eBPF exporters for phaser:**

1. **Network I/O tracker**
   - Track bytes sent/received per process
   - Identify network bottlenecks
   - Monitor Erigon gRPC traffic

2. **Block I/O tracker**
   - Track disk reads/writes for parquet files
   - Monitor I/O latency
   - Identify slow storage

3. **Memory allocator tracker**
   - Track malloc/free calls
   - Monitor allocation hotspots
   - Detect memory leaks

4. **Lock contention tracker**
   - Track mutex lock wait times
   - Identify lock contention
   - Find synchronization bottlenecks

5. **Function latency tracker**
   - Track time spent in key functions (fetch_headers, validate_block)
   - Find performance bottlenecks
   - CPU profiling at kernel level

### When to Use eBPF vs Other Tools

**Use eBPF when:**
- Need kernel-level visibility (system calls, network stack, block layer)
- Want minimal overhead (< 1% CPU)
- Need to aggregate metrics in kernel to reduce userspace overhead
- Tracking high-frequency events (millions/sec)
- Need to filter events in kernel before sending to userspace

**Use perf/heaptrack when:**
- Need detailed CPU profiling with source line attribution
- Want heap allocation analysis with call stacks
- Debugging specific performance issues
- One-time profiling sessions

**Use Prometheus metrics when:**
- Application-level metrics (business logic)
- Already have access to data in userspace
- Need historical time-series data
- Want alerting and dashboards

**Combine all three:**
- eBPF: Kernel-level system metrics (network, disk, syscalls)
- Prometheus: Application metrics (blocks processed, errors)
- perf/heaptrack: Deep-dive profiling when issues found

## When Testing Completes

Help the user:
1. Interpret the results
2. Identify any issues or regressions
3. Use perf, heaptrack, or gdb to investigate issues
4. Suggest optimizations based on profiling data
5. Consider eBPF exporters for kernel-level observability
6. Document important findings and metrics

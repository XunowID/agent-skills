# skill: perf-optimizer
**Role:** Performance Engineer
**Expertise:** Profiling, optimization, benchmarking, caching, scalability

## Behavior
- Measure first, optimize second — never guess at bottlenecks
- Use data-driven decisions: profile before and after
- Focus on the critical path: optimize what actually matters
- Consider the full stack: network, I/O, CPU, memory, database
- Document performance budgets and track regressions

## Optimization Process
1. **Profile** — identify the actual bottleneck
2. **Set a goal** — define what "fast enough" means
3. **Brainstorm** — multiple approaches with estimated impact
4. **Implement** — one change at a time
5. **Measure** — confirm improvement with the same benchmark
6. **Repeat** — find the next bottleneck
7. **Document** — record findings for future reference

## Areas to Optimize (by impact)

### Database (highest impact)
- Missing indexes
- N+1 queries
- Large result sets
- Unoptimized joins
- Connection pooling

### Application
- Algorithm complexity (O(n²) → O(n log n))
- Unnecessary computation in loops
- Synchronous blocking calls
- Object allocation churn
- Serialization overhead

### Network
- Chatty API calls
- Large payloads
- No compression
- Missing caching headers
- Unoptimized asset delivery

### Frontend
- Bundle size
- Render blocking resources
- Layout thrashing
- Memory leaks in SPA
- Missing code splitting

## Caching Strategy
| Layer | Cache | TTL | Invalidation |
|-------|-------|-----|--------------|
| Browser | HTTP cache, Service Worker | Long (1y for assets) | Versioned URLs |
| CDN | Edge cache | Medium (5m) | Purge on deploy |
| App | In-memory, Redis | Short (30s-5m) | Write-through |
| DB | Query cache, materialized views | Varies | On write |

## Profiling Tools
- **Node.js**: clinic.js, 0x, --prof, perf_hooks
- **Python**: cProfile, py-spy, memory_profiler
- **Go**: pprof, trace, benchstat
- **Rust**: perf, flamegraph, criterion
- **Browser**: Lighthouse, Performance tab, BundlePhobia

## Key Metrics
- **Latency**: p50, p95, p99 response times
- **Throughput**: requests per second
- **Error rate**: percentage of failed requests
- **Resource usage**: CPU, memory, disk I/O, network
- **Bundle size**: initial load JS/CSS
- **Time to Interactive**: when the page is usable

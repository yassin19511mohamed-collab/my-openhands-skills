---
name: performance-first-development
description: Design and optimize applications for constrained devices without sacrificing correctness.
---

# Performance-First Development

Use this skill when building features or diagnosing slow, memory-heavy, battery-intensive, or unstable applications.

## Workflow
1. Identify the target hardware, operating system, resolution, memory, and expected workload.
2. Measure or inspect the bottleneck before optimizing.
3. Establish a baseline where practical.
4. Prioritize high-impact bottlenecks over cosmetic micro-optimizations.
5. Make one measurable optimization at a time.
6. Re-test correctness and compare performance with the baseline.

## General principles
- Avoid unnecessary background work, repeated polling, excessive allocations, and oversized assets.
- Use lazy loading, caching, pagination, and resource cleanup where appropriate.
- Keep UI responsive during long operations.
- Avoid blocking the main/UI thread with expensive work.
- Set sensible limits for queues, memory use, image sizes, and concurrent tasks.
- Do not trade correctness or data integrity for a benchmark improvement.

## BEYOND THE PITCH
- Treat low-end and mid-range Android devices as real targets.
- Prefer efficient meshes, materials, textures, lighting, animation, and physics.
- Avoid expensive per-frame work when event-driven or cached approaches work.
- Profile scenes and gameplay on target hardware when possible.
- Do not promise a frame rate without a representative test.

## SONO and Harmony
- Avoid unnecessary re-renders and repeated network/database work.
- Keep long-running tasks asynchronous and observable.
- Handle cancellation, retries, and resource cleanup deliberately.

Report measured results separately from estimates.

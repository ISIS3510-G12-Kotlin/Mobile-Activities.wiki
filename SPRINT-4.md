# 2. Value Proposition

# 3. Micro-Optimizations in ExplorAndes App

As part of improving performance and resource usage, we implemented two micro-optimization strategies: one targeting memory usage during image rendering, and another reducing CPU work during UI rendering. Each optimization follows this process:

1. Profiling analysis before the optimization  
2. Code-level implementation  
3. Post-optimization profiling  
4. Justification and visual evidence  

---

## Optimization 1: Memory Usage in Image Loading

### Initial Profiling

Before any optimization, we observed high memory usage due to repeated loading of event images via Glide. The retained memory size and number of allocations were excessive.

**Before Optimization (Memory Dump)**  
![image](https://github.com/user-attachments/assets/afa4269f-804e-468d-ab3e-01ec8d1cc33f)

### Original Code (Before Optimization)

![image](https://github.com/user-attachments/assets/d2ea36e4-8c88-4348-9162-eaa370987f3b)

### Code after optimization

We added memory and disk cache logic to avoid redundant image loading and improve scroll performance.

![image](https://github.com/user-attachments/assets/f90c6c30-3971-4596-97e1-03969c3e8082)

### Results After Optimization

![image](https://github.com/user-attachments/assets/b3d0df07-a3e4-4ac0-9b2d-d048657dee01)

**Outcome:** Reduced retained memory size and fewer allocations during scroll, confirming better memory efficiency.

## Optimization 2: CPU Usage in RecyclerView Bind

### Initial Profiling

The profiler revealed unnecessary UI updates in `onBindViewHolder`, especially from frequent updates to `TextView` and `View.visibility`, even when data had not changed.

**Before Optimization (CPU Profiler)**  
![image](https://github.com/user-attachments/assets/a3e542fd-8e8e-45dd-8828-31489acc6f72)
![image](https://github.com/user-attachments/assets/986f281f-12c8-456f-bbc9-64957f97b0d7)

---

### Original Code (Before Optimization)

![image](https://github.com/user-attachments/assets/0f6d219b-fb6e-4085-8fab-413c4b387015)

### Code After Optimization

Optimized by checking if the value had actually changed before calling setText.

![image](https://github.com/user-attachments/assets/9d250d43-f99f-4a5c-8038-639ea9993824)

### Results After Optimization

### After Optimization (CPU Profiler)

![image](https://github.com/user-attachments/assets/1e23a89c-077a-4923-91d5-af4fd535bb7b)
![image](https://github.com/user-attachments/assets/bc8ffd6f-f6aa-49cb-9764-f8a37e337d49)

**Outcome:** Reduced CPU work on the main thread and smoother scroll performance, with fewer spikes on profiler graphs.

### Summary of Improvements

| Area     | Before                                      | After                                              | Outcome                     |
|----------|---------------------------------------------|----------------------------------------------------|-----------------------------|
| Memory   | Frequent Glide reloads, high retained size  | Cached images in memory and disk                   | Less memory used, faster scroll |
| CPU (UI) | Redundant setText and visibility calls      | Conditional updates only when changed              | Less main thread usage      |

# 5. Views Implemented



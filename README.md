# ⚙️ Advanced Process Scheduler in XV6
### Priority Scheduling with Dynamic Aging

![OS](https://img.shields.io/badge/OS-xv6-black?style=for-the-badge)
![C](https://img.shields.io/badge/C-Language-blue?style=for-the-badge&logo=c)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Institution](https://img.shields.io/badge/IIITDM-Kancheepuram-orange?style=for-the-badge)

> An advanced CPU process scheduler implemented inside the xv6 OS kernel, replacing the default Round Robin scheduler with a **Priority Scheduler + Dynamic Aging** mechanism to eliminate starvation.

---

## 👩‍💻 Team Members

| Name | Roll Number |
|------|-------------|
| S. Nagarani | CS23B1060 |
| B. Harshini | CS23B1064 |
| P. Keerthana | CS23B1071 |
| Ch. Manaswitha | CS23B1101 |

**Department of Computer Science, IIITDM Kancheepuram**
**December 2025**

---

## 📌 Problem Statement

The default xv6 scheduler uses **Round Robin (RR)** scheduling:
- Every process gets equal CPU time regardless of importance
- No concept of process priority
- No aging — low priority processes can starve forever
- No starvation detection

---

## 🎯 Objectives

1. Implement **priority-based scheduling** — the highest priority process runs first
2. Add **dynamic aging** — waiting processes get their priority boosted over time to prevent starvation
3. Expose `set_priority` and `get_priority` as **system calls** for user-level control

---

## 🧠 How It Works

### 🔵 Original XV6 Scheduler (Round Robin)
The default scheduler scans the process table linearly and gives each `RUNNABLE` process equal CPU time in a circular fashion — no process is treated differently.

### 🟢 Our Modified Scheduler (Priority + Aging)

#### Priority Scheduling
- Each process has a `priority` field (higher value = more CPU time)
- On every scheduling decision, the scheduler picks the **highest priority RUNNABLE** process
- Default priority is set to `5` (medium) at process creation

#### Dynamic Aging
- Each process tracks a `waiting_time` counter
- Every scheduler loop tick, waiting processes have their counter incremented
- If `waiting_time >= 5`, the process priority is boosted by 1 (capped at max priority 10)
- When a process finally gets CPU time, its `waiting_time` resets to `0`

```c
if (waiting_time >= 5)
    priority = priority + 1;  // boost priority
else
    waiting_time = 0;         // reset if running
```

---

## 🛠️ Files Modified in xv6

| File | Change |
|------|--------|
| `proc.h` | Added `priority`, `original_priority`, `waiting_time` fields to `struct proc` |
| `proc.c` | Modified `allocproc()` to initialize new fields; replaced scheduler loop; added `set_proc_priority()` and `get_proc_priority()` helpers |
| `syscall.h` | Added `SYS_set_priority` (22) and `SYS_get_priority` (23) |
| `syscall.c` | Registered the new syscall handlers |
| `sysproc.c` | Implemented `sys_set_priority()` and `sys_get_priority()` |
| `user.h` | Declared `set_priority()` and `get_priority()` for user programs |
| `usys.S` | Added `SYSCALL(set_priority)` and `SYSCALL(get_priority)` |
| `init.c` | Modified to launch `high`, `mid`, `low` test processes with assigned priorities |
| `Makefile` | Added `low`, `mid`, `high` to `UPROGS` and `EXTRA` sections |

---

## 🧪 Test Programs

Three test programs were created to observe scheduler behavior:

| Program | Priority Assigned | Behavior |
|---------|------------------|----------|
| `high.c` | 10 (HIGH) | Runs most frequently |
| `mid.c` | 5 (MID) | Runs moderately |
| `low.c` | 1 (LOW) | Runs least, but aging prevents starvation |

---

## 🚀 How to Run

> Requires: xv6-public source, QEMU, GCC

```bash
# Navigate to xv6 directory
cd xv6-public

# Clean previous builds
make clean

# Build the kernel
make

# Run in QEMU emulator
make qemu
```

---

## 📊 Results & Observations

### Round Robin Output (Before)
- Pattern: `LOW → MID → HIGH` (all treated equally, no priority)

### Priority Scheduler Output (After)
- `HIGH` runs first and most frequently ✅
- `LOW` still gets CPU time periodically — **no starvation** ✅
- Pattern shifts from `HIGH-MID-LOW` to `HIGH-LOW-MID` at some point — **proof of aging** ✅

---

## 📁 Repository Contents

```
xv6-priority-scheduler/
│
├── report.pdf       # Full project report with implementation details
└── README.md
```

> ⚠️ The modified xv6 source files are not included in this repo.
> To reproduce, apply the changes described in `report.pdf` to a fresh clone of [xv6-public](https://github.com/mit-pdos/xv6-public).

---

## 🔮 Future Enhancements

- Multi-Level Feedback Queue (MLFQ) scheduler
- Real-time scheduling classes (RR / FIFO)
- CPU burst-based scheduling
- Per-process configurable time quantum

---

## 📄 Reference

- [xv6-public by MIT PDOS](https://github.com/mit-pdos/xv6-public)
- Course: Operating Systems — IIITDM Kancheepuram

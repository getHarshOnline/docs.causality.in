---
title: "Reckon Tasks Module"
description: "Choose a task to study a particular memory challenge, or implement BaseTask to add your own."
---

<a id="reckon&#45;tasks&#45;module"></a>

Choose a task to study a particular memory challenge, or implement `BaseTask` to add your own\. Each runner receives a memory manager and returns its task\-specific results\. When testing a retention policy, keep the task settings and seeds matched so you can interpret a difference\.

<a id="purpose"></a>

## Task Descriptions {#task-descriptions}

### Task A: Key\-Door Navigation {#task-a-key-door-navigation}

A grid\-navigation task with an early colored\-key cue and a later door choice\. A wall forces the controller through one of two doors\. It reads that episode's cue once and goes right for blue and left otherwise\. Green does not identify which door opens, and an absent cue gets the same fixed left guess\. Each query attempt counts as a read, including an empty result\. Records can carry across episodes, but each choice asks for the current episode's key\. One slot holds that cue until its decision, so this workload checks that memory is used without necessarily telling retention rankings apart\. The [task manual](/reckon/tasks-and-benchmarks) explains the controller and the exploratory comparison's limits\.

| Property | Value |
| --- | --- |
| **Challenge** | Retain and retrieve a cue within an episode |
| **Memory Need** | Cue\-outcome associations |
| **Success Metric** | Episodes reaching the goal / episodes; `mean_return` uses the same binary reward |
| **Reference** | [docs/09\-Tasks\-Benchmarks\.md](/reckon/tasks-and-benchmarks) |

### Task B: Multi\-Armed Bandit {#task-b-multi-armed-bandit}

A bandit task whose optimal arm depends on a changing hidden mode, with occasional mode indicators\. The runner re\-reads the retained indicator before choosing an arm\. It still prunes stale indicators at tracked switches and when a newer one arrives; each episode reports these task\-directed prunes separately from the retention policy\. The seed creates separate environment and action streams, so missing memory can increase random exploration without changing modes, indicator arrivals or reward noise in the paired run\.

| Property | Value |
| --- | --- |
| **Challenge** | Track mode changes and use the available indicators |
| **Memory Need** | Retained mode indicators used at each arm choice |
| **Success Metric** | `mean_regret` per step and `mean_return` per episode; detection lag is in `raw_data` |
| **Reference** | [docs/09\-Tasks\-Benchmarks\.md](/reckon/tasks-and-benchmarks) |

### Task C: Continual Learning {#task-c-continual-learning}

A sequence of classification subtasks with rotating decision boundaries\. The runner trains a linear classifier, writes misclassified examples and retrieves retained examples for replay\.

| Property | Value |
| --- | --- |
| **Challenge** | Catastrophic forgetting |
| **Memory Need** | Examples retained for replay across subtasks within an episode |
| **Success Metric** | Final accuracy averaged over subtasks, and the positive drop from earlier post\-training accuracy to final accuracy |
| **Reference** | [docs/09\-Tasks\-Benchmarks\.md](/reckon/tasks-and-benchmarks) |

### Task D: Interactive Tutoring {#task-d-interactive-tutoring}

A structured simulation of student misconceptions, questions and hints across sessions\. It records which hints succeeded for each concept; it is not a dialogue\-model evaluation\. Each episode has an independently seeded starting student, concept choices and hint choices\. Response randomness is assigned to the question index, so skipped hints cannot shift a later question’s draw\. Student state and the eligible concepts may still diverge because the hints have different effects\.

| Property | Value |
| --- | --- |
| **Challenge** | Reuse concept/hint associations across simulated sessions |
| **Memory Need** | Records of effective hints; the environment maintains its own student state |
| **Success Metric** | Fraction of initial misconceptions cleared, averaged over episodes; an episode with none initially uses one |
| **Reference** | [docs/09\-Tasks\-Benchmarks\.md](/reckon/tasks-and-benchmarks) |

## BaseTask Interface {#basetask-interface}

All tasks inherit from `BaseTask` and implement:

| Method/Property | Purpose |
| --- | --- |
| `name` | Human\-readable task identifier |
| `description` | Brief explanation of the task |
| `run(cmm, num_episodes, seed, *, reset_memory=False, learn_utility=True)` | Execute task and return `TaskResult` |

## Execution Flow {#execution-flow}

This schematic shows possible memory operations\. Each task owns its schedule; not every step writes, reads and updates a score\. By default the four runners carry records, scores and retained events across episodes\. `reset_memory=True` selects empty memory at each boundary\. Each episode has an `EpisodeContext`; retrieval is tracked and the outcome reaches `observe()`, unless `learn_utility=False` selects the fixed\-score comparison\. Both settings appear in `raw_data`\. Task and environment state have their own lifetimes\.

```mermaid
flowchart LR
    subgraph Setup["Setup"]
        Init["Initialize task"]
        SetEp["cmm.set_episode()"]
    end

    subgraph Loop["Episode Loop"]
        Step["Execute step"]
        Write["cmm.write()"]
        Read["cmm.retrieve()"]
        Score["cmm.observe()"]
    end

    subgraph Finalize["Finalize"]
        Compute["Compute metrics"]
        Return["Return TaskResult"]
    end

    Init --> SetEp
    SetEp --> Step
    Step --> Write
    Write --> Read
    Read --> Score
    Score --> Step
    Step --> Compute
    Compute --> Return
```

## Integration {#integration}

### Outcome credit {#outcome-credit}

Key\-Door reports its final binary reward; Continual reports final mean accuracy; Tutor reports the fraction of misconceptions cleared\. Each divides that episode’s supplied outcome among records retrieved in its context\. Bandit clears retrieval credit at each arm choice and reports the resulting reward immediately\. These are learned utility signals, not measured record\-ablation effects\. Continual and Tutor label their hand\-supplied initial importance in record metadata, apart from learned utility, and Tutor no longer adds a hand\-set half point to utility\. The importance\-only comparison can use that metadata as its input\.

### With CLI {#with-cli}

Tasks are invoked via CLI:

```
reckon run --task keydoor --episodes 100 --budget-slots 50
```

The `TASKS` registry in [`cli.py`](/reckon/source/src/reckon/cli-py) maps CLI names to task classes\. [`tasks/__init__.py`](/reckon/source/src/reckon/tasks/__init__-py) &#101;xports the classes\. One CLI invocation runs the selected task; it does not arrange all baseline arms or run record probes\.

### With Metrics {#with-metrics}

The four runners construct `PerformanceMetrics`, `MemoryEfficiencyMetrics` and a `diagnostics` dictionary with task\-specific names\. They do not automatically call the memory or usage/oracle helpers or invoke contract evaluation\. Key\-Door reports `successful_stored_key_episode_fraction`; Continual reports `one_minus_mean_forgetting`; Tutor distinguishes mean episode and pooled effective\-hint read fractions\. The exact producers and denominators are in [Tasks and Benchmarks](/reckon/tasks-and-benchmarks)\. Historical runs keep their original keys and source identity\.

Keep raw episode data and the producer with each value\. A usage association, an oracle label and a measured intervention contrast establish different things; the [metrics guide](/reckon/python/metrics) explains the helper and evaluator paths\.

<a id="task&#45;design&#45;principles"></a>

## Add a task {#add-a-task}

Implement `name`, `description` and `run(cmm, num_episodes, seed, *, reset_memory=False, learn_utility=True)`\. Use the supplied seed to initialize the task's random state\. Set the logical step before memory operations, and choose carry or reset explicitly when calling `set_episode()`\. Retained events share the native finite buffer; drain them before they are overwritten\.

Keep state outside the manager explicit: a classifier, local belief or environment history can retain information even after CMM pruning\. Report the outcome and denominator your runner actually computes\. Supply necessary\-cue labels only where the task provides them, and use a separate intervention experiment to test a record's contribution\.

<Accordion title="Source map and dependencies" id="gazette-layout-0" className="gazette-layout-disclosure" _disabled>

## Architecture {#architecture}

```mermaid
flowchart TB
    subgraph TaskExecution["Task Execution"]
        BaseTask["BaseTask (ABC)"]
        TaskA["KeyDoorTask"]
        TaskB["BanditTask"]
        TaskC["ContinualTask"]
        TaskD["TutorTask"]
    end

    subgraph Dependencies["Dependencies"]
        CMM["CausalMemoryManager"]
        Metrics["Metrics Module"]
    end

    subgraph Output["Output"]
        Result["TaskResult"]
    end

    TaskA --> BaseTask
    TaskB --> BaseTask
    TaskC --> BaseTask
    TaskD --> BaseTask

    BaseTask --> CMM
    BaseTask --> Metrics
    BaseTask --> Result
```

## Module Structure {#module-structure}

Implement the `BaseTask` interface when adding a runner\. For a concrete example, trace the cue handling in `task_a_keydoor.py` or the replay loop in `task_c_continual.py`\.

</Accordion>

<a id="maintenance&#45;gotchas"></a>

## Troubleshooting {#troubleshooting}

1. **Random Seeds**: Always use the provided `seed` parameter for reproducibility\. Initialize RNG at task start\.

2. **Episode Reset**: The task’s `reset_memory` option controls CMM state independently of task or environment resets\. Carried records keep their original episode identity, while new events use the current episode\.

3. **Testing necessity**: A record may appear in a successful run without affecting its outcome\. Keep counts and labels separate from tests that change the record\.

4. **Step Synchronization**: Call `cmm.set_step()` before each memory operation for correct timestamps\.

5. **Metric Computation Order**: The current runners construct metrics from their own counters\. An optional `MemoryEfficiencyMetrics.from_cmm()` call drains the event log; save the events you need before calling it, and check the [helper's expected event shape](/reckon/python/metrics#memoryefficiencymetrics)\.

<a id="further&#45;reading"></a>

## Related guides {#related-guides}

- [Parent: Main Module](/reckon/python/overview)
- [Tasks and Benchmarks Spec](/reckon/tasks-and-benchmarks)
- [Metrics Module](/reckon/python/metrics)
- [Memory Module](/reckon/python/memory)

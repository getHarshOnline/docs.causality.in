---
title: "Q-MUON: Quantum MUON"
description: "Q-MUON asks what a quantum version of MUON could learn, and whether it could do so better than a suitable classical unit at the same total cost."
---

<a id="q&#45;muon&#45;quantum&#45;muon"></a>

Q\-MUON asks what a quantum version of [MUON](https://causality.in/muon/) could learn, and whether it could do so better than a suitable classical unit at the same total cost\. It has yet to demonstrate either\. The design puts gates, entanglement and quantum communication inside the unit and keeps MUON’s slot contract unchanged\. [Q\-HENA](https://causality.in/q-hena/) would compose those units into a swarm\. Harsh Joshi develops Q\-MUON for RawThoughts Enterprises Private Limited within the [Causality](https://causality.in) research programme\. The [manual](/q-muon/overview) introduces the proposed unit\.

The repository forks MUON and contains a kernel that re\-exports MONAD and a paper with an abstract\. The first step is to mirror a fixed classical MUON revision and review how to adapt it\. Small\-scale quantum learning supplies examples for that research\.

Planned quantum work includes gate kernels in `kernel/qpu/` for Qiskit and Cirq, Q\-MUON’s own communication protocols in `protos/q-muon/`, and Python wrappers for Qiskit, Cirq and PennyLane\.

The proposed stack has parallel classical and quantum paths, sharing MONAD’s formal core:

```text
Classical: MONAD → MUON  → HENA
Quantum:   MONAD → Q-MUON → Q-HENA
```

[Reckon](https://causality.in/reckon/) supplies the record protocol and measurement tools for comparisons along both paths\. The diagram describes the design; Q\-MUON’s current kernel still depends only on MONAD\.

## Building {#building}

The [build guide](/q-muon/building) gives the prerequisites, kernel check and paper validation commands, including offline checks and how to interpret warnings and skipped checks\. These checks build the kernel against MONAD and typeset the paper; they do not test quantum behaviour or advantage\.

## Licence {#licence}

RawThoughts Enterprises Private Limited applies [AGPL\-3\.0\-or\-later](/q-muon/source/LICENSE) to the work it controls here\. The [fork additions and inherited files](/q-muon/source/LICENSE-ADDITIONS) identify the paper and scaffold and their sources\. Inherited files and dependencies keep their applicable terms and notices\. The release review establishes the grants and notices for the exact tree\.

Commercial use is permitted under the applicable licence\. Alternative terms require a separate written agreement with RawThoughts Enterprises Private Limited, which can grant them only for material it is entitled to relicense; this repository grants none\. See [NOTICE](/q-muon/source/NOTICE) for ownership, [CITATION\.cff](/q-muon/source/CITATION-cff) for citation and [CONTRIBUTING\.md](/q-muon/source/CONTRIBUTING-md) for contribution requirements\. Outside contributions remain closed pending review of the [draft agreement](/q-muon/source/CLA-md) and a way to record acceptance\.

## Related repositories {#related-repositories}

| Repository | Relationship |
| --- | --- |
| [MUON](https://causality.in/muon/) | The classical unit; this fork's upstream |
| [MONAD](https://causality.in/monad/) | The formal core; the kernel's only dependency |
| [Q\-HENA](https://causality.in/q-hena/) | The quantum swarm, which would compose Q\-MUON units |

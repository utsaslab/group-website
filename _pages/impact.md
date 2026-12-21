---
title: "Impact"
layout: gridlay
permalink: /impact/
papers:
  pasha_tigon: "Yibo Huang, Newton Ni, Prof. Vijay Chidambaram, Emmett Witchel and Dixin Tang introduced [Pasha at CIDR 2025](https://vldb.org/cidrdb/papers/2025/p8-huang.pdf). They coauthored [Tigon at OSDI 2025](https://www.usenix.org/conference/osdi25/presentation/huang-yibo) with Haowei Chen and Yan Sun."
  power: "[PoWER Never Corrupts](https://www.usenix.org/conference/osdi25/presentation/leblanc) appeared at OSDI 2025. Hayley LeBlanc and Prof. Vijay Chidambaram at UT Austin coauthored the paper with researchers from Microsoft and MIT."
  paio: "[PAIO](https://www.usenix.org/conference/fast22/presentation/macedo) appeared at FAST 2022. Prof. Vijay Chidambaram coauthored the paper with Ricardo Macedo, José Pereira and João Paulo of INESC TEC and the University of Minho, and Yusuke Tanimura and Jason Haga of Japan’s AIST."
  par: "[Protocol-Aware Recovery for Consensus-Based Storage](https://www.usenix.org/conference/fast18/presentation/alagappan) appeared at FAST 2018. Eric Lee and Prof. Vijay Chidambaram at UT Austin coauthored the paper with Ramnatthan Alagappan, Aishwarya Ganesan and colleagues at UW–Madison."
  splinter: "[SplinterDB](https://www.usenix.org/conference/atc20/presentation/conway) appeared at ATC 2020. Prof. Vijay Chidambaram coauthored the paper with researchers from VMware, Rutgers and Dropbox."
  stalls: "[Data Stalls](https://www.vldb.org/pvldb/vol14/p771-mohan.pdf) appeared at VLDB 2021. Jayashree Mohan and Prof. Vijay Chidambaram wrote the paper with Amar Phanishayee and Ashish Raniwala at Microsoft."
  pebbles: "[PebblesDB](https://www.cs.utexas.edu/~vijay/papers/sosp17-pebblesdb.pdf) appeared at SOSP 2017. Pandian Raju, Rohan Kadekodi and Prof. Vijay Chidambaram coauthored the paper with Ittai Abraham of VMware Research."
  alice: "[ALICE](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/pillai) grew out of an OSDI 2014 paper by Thanumalayan S. Pillai, Vijay Chidambaram and colleagues at UW–Madison."
  crash: "[CrashMonkey and ACE](https://www.usenix.org/conference/osdi18/presentation/mohan) featured in an OSDI 2018 paper by Jayashree Mohan, Ashlie Martinez, Soujanya Ponnapalli, Pandian Raju and Prof. Vijay Chidambaram at UT Austin."
  check: "[CheckFreq](https://www.usenix.org/conference/fast21/presentation/mohan) appeared at FAST 2021. Jayashree Mohan and Prof. Vijay Chidambaram coauthored the paper with Amar Phanishayee of Microsoft Research."
  taccl: "[TACCL](https://www.usenix.org/conference/nsdi23/presentation/shah) appeared at NSDI 2023. Aashaka Shah and Prof. Vijay Chidambaram coauthored the paper with researchers from Microsoft and Cornell."
  split: "[SplitFS](https://www.cs.utexas.edu/~vijay/papers/sosp19-splitfs.pdf) appeared at SOSP 2019. Rohan Kadekodi, Se Kwon Lee and Prof. Vijay Chidambaram worked with researchers from Georgia Tech, Penn State and VMware Research."
---

<div class="impact" markdown="1">

# Impact

Industry teams have adopted our tools and used our ideas to design products. Our research has influenced hundreds of academic papers and is taught in university courses.

## Industry and open source

<details markdown="1">
<summary markdown="0">VMware integrates SplinterDB into vSAN 8.0</summary>

{{ page.papers.splinter }}

SplinterDB is a key-value store designed to take advantage of fast NVMe drives. [VMware Research and the vSAN product team](https://blogs.vmware.com/opensource/2022/06/15/introducing-splinterdb-high-performing-key-value-store/) developed its core data structures together. In a [Cornell interview](https://bowers.cornell.edu/news-stories/meet-new-faculty-alex-conway), lead author Alex Conway confirmed that VMware shipped SplinterDB in **vSAN 8.0**.

</details>

<details markdown="1">
<summary markdown="0">TigerBeetle uses protocol-aware recovery to handle corrupted logs</summary>

{{ page.papers.par }}

[TigerBeetle’s safety documentation](https://docs.tigerbeetle.com/concepts/safety/) explains how its financial database uses protocol-aware recovery to stay available when a replica’s write-ahead log is corrupted. The database can repair damaged data using intact copies on other replicas.

[Ram Alagappan](https://ramalagappan.github.io/) confirms that the paper’s corruption-tolerant replication protocol (CTRL) runs in production at TigerBeetle. [The University of Illinois](https://siebelschool.illinois.edu/news/Alagappan-Ganesan-Tigerbeetle) also documents the adoption.

</details>

<details markdown="1">
<summary markdown="0">An Azure Storage prototype integrates CapybaraKV</summary>

{{ page.papers.power }}

The team used PoWER to verify that CapybaraKV, a key-value store for persistent memory, could recover after a crash. They [integrated CapybaraKV into a Rust prototype of an Azure Storage system](https://www.usenix.org/system/files/osdi25-leblanc.pdf#page=3) and [benchmarked it in Azure Storage’s test environment](https://www.usenix.org/system/files/osdi25-leblanc.pdf#page=14) on Windows with battery-backed memory.

</details>

<details markdown="1">
<summary markdown="0">Facebook researchers propose protecting ZippyDB’s log with protocol-aware recovery</summary>

{{ page.papers.par }}

[Facebook engineers and their collaborators](https://www.usenix.org/conference/atc19/presentation/tai) built DIRECT, a system for recovering from storage errors, and tested it on ZippyDB using Facebook production traces.

Their paper cites our work (reference 20) when describing how an extra log entry could protect [ZippyDB’s Paxos log](https://www.usenix.org/system/files/atc19-tai.pdf#page=8) and [HDFS metadata logs](https://www.usenix.org/system/files/atc19-tai.pdf#page=6) against bit errors. [Ram Alagappan](https://ramalagappan.github.io/) identifies this as an example of our research influencing Facebook’s designs. The paper leaves open whether Facebook deployed this specific safeguard.

</details>

<details markdown="1">
<summary markdown="0">CockroachDB and HashiCorp weigh recovery options for corrupted logs</summary>

{{ page.papers.par }}

* In a [CockroachDB storage engine discussion](https://github.com/cockroachdb/pebble/issues/453), developers used the paper’s example to explain how discarding a damaged log entry could cause an entire cluster to lose committed data.
* [HashiCorp’s Raft log design notes](https://github.com/hashicorp/raft-wal/blob/main/README.md#published-paper-on-consensus-disk-recovery) compare the paper’s recovery strategy with their own. The team decided against recovering lost records from peer replicas because doing so would have required major changes to its Raft library.

</details>

<details markdown="1">
<summary markdown="0">Meta accounts for data stalls in recommendation model training</summary>

{{ page.papers.stalls }}

GPUs can sit idle while training data arrives. Our study showed how to measure two causes separately. **Fetch stalls** occur while the system reads data from storage. **Prep stalls** occur while it prepares the data for training.

[Meta’s engineers (§3.2, reference 57)](https://arxiv.org/pdf/2108.09373#page=4) cite our study when explaining how they balance preprocessing capacity against the risk of leaving GPUs idle. Their Data PreProcessing Service scales the number of workers that prepare data to keep pace with training jobs across Meta’s data centers.

</details>

<details markdown="1">
<summary markdown="0">TiKV reduces writes with compaction guards</summary>

{{ page.papers.pebbles }}

In PebblesDB, we introduced *guards* that divide the key space into ranges so the database can reorganize data without rewriting unrelated keys. [TiKV engineer James Zhang](https://dataturbo.medium.com/reduce-45-write-io-for-tikv-by-introducing-compaction-guard-76cab0a9e7c4) describes how his team applied this idea to TiKV. In their bulk insert experiment, **write amplification fell by 45%**.

[TiKV’s implementation](https://github.com/tikv/tikv/blob/master/components/raftstore/src/store/compaction_guard.rs) splits files at Region boundaries. [PingCAP’s configuration guide](https://docs.pingcap.com/tidb/stable/tikv-configuration-file/#enable-compaction-guard) documents where this feature is enabled by default.

</details>

<details markdown="1">
<summary markdown="0">Dgraph and HashiCorp test crash recovery with ALICE</summary>

{{ page.papers.alice }}

* [Dgraph Labs](https://discuss.dgraph.io/t/making-badger-crash-resilient-with-alice-dgraph-blog/1685) used ALICE to find and fix **two crash recovery bugs** in Badger, its key-value store.
* [HashiCorp](https://github.com/hashicorp/raft-wal/blob/main/alice/README.md) incorporated code from Dgraph’s version of ALICE into its own test suite for Raft’s write-ahead log. The tests cover appending entries and removing them from either end of the log.

</details>

<details markdown="1">
<summary markdown="0">Crash testing uncovers a Btrfs bug</summary>

{{ page.papers.crash }}

Our [CrashMonkey and ACE tests](https://github.com/utsaslab/crashmonkey/blob/master/newBugs.md) found a case where a directory and its contents disappeared after a crash, even after an application explicitly synced the directory. Btrfs developer Filipe Manana credited our report in [a patch that fixes how Btrfs saves the directory changes](https://www.mail-archive.com/linux-btrfs@vger.kernel.org/msg77875.html).

</details>

## Industry and research lab benchmarks

<details markdown="1">
<summary markdown="0">Researchers test PAIO on Japan’s ABCI supercomputer</summary>

{{ page.papers.paio }}

During his [internship at AIST](https://rgmacedo.github.io/files/general/rgmacedo-cv.pdf#page=2), Ricardo Macedo investigated how to guarantee storage bandwidth for jobs sharing an ABCI node. The team [tested PAIO with four TensorFlow jobs](https://www.usenix.org/system/files/fast22-macedo.pdf#page=13). PAIO maintained each job’s minimum bandwidth and shared spare capacity among active jobs. [Three jobs finished 39, 15 and 3 minutes sooner](https://www.usenix.org/system/files/fast22-macedo.pdf#page=14) than with fixed bandwidth limits.

</details>

<details markdown="1">
<summary markdown="0">Alibaba Cloud benchmarks FlowCheck against CheckFreq</summary>

{{ page.papers.check }}

Alibaba Cloud researchers and their university collaborators used CheckFreq as a baseline for [FlowCheck](https://jhc.sjtu.edu.cn/~bjiang/papers/Huang_EuroSys2025_FlowCheck.pdf#page=10). They measured how saving checkpoints affected training time for BERT, RoBERTa, GPT and Llama 2.

</details>

<details markdown="1">
<summary markdown="0">Microsoft Research compares TE-CCL with TACCL</summary>

{{ page.papers.taccl }}

Microsoft Research and collaborators ran our TACCL code to evaluate [TE-CCL (§6.1)](https://www.sivak.dev/assets/pdf/sigcomm24_teccl.pdf#page=9). They compared how quickly the tools generated communication schedules and how much bandwidth those schedules delivered, checking their estimates on AMD hardware.

</details>

## Academic impact

<details markdown="1">
<summary markdown="0">XTRA builds on Tigon and its implementation of Pasha</summary>

{{ page.papers.pasha_tigon }}

Pasha describes how servers can share database records through CXL memory. [Tigon implements that architecture](https://github.com/ut-datasys/tigon). Three research teams used Tigon’s code or design in different ways.

* [XTRA](https://github.com/cszjyang/xtra) built its prototype on Tigon’s code. The team reused the virtual machines and benchmark framework to compare XTRA with Tigon and Sundial-CXL under the same conditions.
* [MEGALON](https://www.usenix.org/system/files/osdi26-hu-jiyu.pdf#page=5) ran Tigon’s public code to measure how throughput changed as more transactions accessed records on multiple servers.
* [Prism](https://dassl-uiuc.github.io/pdfs/papers/prism.pdf#page=13) reimplemented Tigon’s index and cache coherence mechanism without the transaction layer to compare indexing performance.

</details>

<details markdown="1">
<summary markdown="0">Mixtera evaluates data loading during pretraining</summary>

{{ page.papers.stalls }}

Data stalls were a key concern in the [Mixtera pretraining experiments](https://arxiv.org/pdf/2502.19790#page=12). The researchers cite our study (reference 43) when explaining why they measured tokens per second to check whether changing the mix of training data left GPUs waiting.

</details>

<details markdown="1">
<summary markdown="0">EvenDB and DiffKV compare performance with PebblesDB</summary>

{{ page.papers.pebbles }}

PebblesDB served as a comparison point for other key-value stores. [EvenDB (§5.4)](https://iditkeidar.com/wp-content/uploads/files/ftp/EvenDB.pdf#page=13) compared performance across stores, while [DiffKV](https://www.usenix.org/system/files/atc21-li-yongkun.pdf#page=10) measured how value size affects throughput and write amplification.

</details>

<details markdown="1">
<summary markdown="0">F2FSJ researchers test crash recovery with CrashMonkey</summary>

{{ page.papers.crash }}

CrashMonkey helped the [F2FSJ researchers](https://www.usenix.org/system/files/osdi25-cui.pdf#page=13) check whether their file system recovered correctly after crashes during file renames, creations and deletions.

</details>

<details markdown="1">
<summary markdown="0">KucoFS researchers benchmark SplitFS with Redis</summary>

{{ page.papers.split }}

SplitFS was one of the file systems the [KucoFS team](https://www.usenix.org/system/files/fast21-chen-youmin.pdf#page=12) tested with Redis to study the cost of appending and syncing data on persistent memory.

</details>

<details markdown="1">
<summary markdown="0">CheckFreq inspires a checkpointing baseline for ECCHECK</summary>

{{ page.papers.check }}

CheckFreq inspired a baseline in the [ECCHECK evaluation](https://i2.cs.hku.hk/~cwu/papers/gcqi-icdcs25.pdf#page=9). The researchers copied model state from GPU to CPU memory, then wrote it to remote storage while training continued.

</details>

<details markdown="1">
<summary markdown="0">University courses and textbooks</summary>

The [data engineering chapter of *Introduction to Machine Learning Systems*](https://harvard-edge.github.io/cs249r_book_dev/vol1/04_data_engineering/04_data_engineering.html) uses our measurements across nine vision and audio models to explain how data stalls can dominate training time.

The University of Illinois Urbana-Champaign included PebblesDB and SplinterDB in its [graduate storage systems course](https://ramn.web.illinois.edu/courses/fall22/cs598/schedule.html). The University of Washington used SplitFS to teach [file system design for persistent memory](https://courses.cs.washington.edu/courses/cse550/22au/slides/13-file-systems-discussion.pdf#page=26).

</details>

<details markdown="1">
<summary markdown="0">Citations and GitHub stars</summary>

Counts as of December 2026, rounded down to the nearest ten. We list only counts of 100 or more. Each count links to the paper’s OpenAlex record or the project’s GitHub repository. A dash means no figure is listed.

| Work | Citations | GitHub stars |
|:-----|----------:|-------------:|
| PebblesDB | [380+](https://openalex.org/works/W2764131694) | [520+](https://github.com/utsaslab/pebblesdb) |
| SplitFS | [230+](https://openalex.org/works/W2973470836) | [170+](https://github.com/utsaslab/SplitFS) |
| CheckFreq | [230+](https://openalex.org/works/W3115029474) | — |
| Data Stalls | [200+](https://openalex.org/works/W3043413334) | — |
| RECIPE | [200+](https://openalex.org/works/W2975438130) | [190+](https://github.com/utsaslab/RECIPE) |
| SplinterDB | [100+](https://openalex.org/works/W3042647542) | [730+](https://github.com/vmware/splinterdb) |
| CrashMonkey | — | [210+](https://github.com/utsaslab/crashmonkey) |
| MONeT | — | [170+](https://github.com/utsaslab/MONeT) |
{: .table .table-striped }

</details>

</div>

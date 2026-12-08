# NDN Traffic Traces: packet captures from the Named Data Networking testbed

Real Named Data Networking (NDN) traffic, captured daily on routers of the global [NDN testbed](https://named-data.net/ndn-testbed/) since April 2023.
The dataset holds `pcapng` packet traces from universities and research labs in the United States, Brazil, Europe, India and Japan.

## How to get the traces

**Email [sshannigrahi@tntech.edu](mailto:sshannigrahi@tntech.edu?subject=NDN%20traffic%20trace%20request) with the dates and nodes you need.**
The trace files are not hosted in this repository.

[FILE_LIST.csv](FILE_LIST.csv) lists every available file with its date, node, size and SHA-256 checksum.

## Cite this paper

Publications that use these traces should cite:

> S. Timilsina, D. Pesavento, J. Shi, S. Shannigrahi, and L. Benmohamed, "Capture and Analysis of Traffic Traces on a Wide-Area NDN Testbed,"
> in *Proceedings of the 10th ACM Conference on Information-Centric Networking (ICN '23)*, 2023, pp. 101-108. https://doi.org/10.1145/3623565.3623707

```bibtex
@inproceedings{timilsina2023ndntraces,
  author    = {Timilsina, Sankalpa and Pesavento, Davide and Shi, Junxiao and Shannigrahi, Susmit and Benmohamed, Lotfi},
  title     = {Capture and Analysis of Traffic Traces on a Wide-Area {NDN} Testbed},
  booktitle = {Proceedings of the 10th ACM Conference on Information-Centric Networking},
  year      = {2023},
  pages     = {101--108},
  publisher = {Association for Computing Machinery},
  doi       = {10.1145/3623565.3623707}
}
```

## About the dataset

| | |
|---|---|
| Capture period | 2023-04-19 to 2026-12-08 (file list as of 2026-12-08) |
| Files | 20,123 (149.6 GB compressed) |
| Format | pcapng, compressed with Zstandard |
| Capture tool | [ndntdump](https://github.com/usnistgov/ndntdump) in a Docker container on each router |
| Capture setup | [unit configuration files](https://github.com/tntech-ngin/ndn-traffic-capture-scripts) |
| License | [Open Data Commons Attribution (ODC-By) 1.0](http://opendatacommons.org/licenses/by/1.0/) |

From 2023-04-19 to 2023-06-09 each capture ran for three hours a day.

## Capture nodes

| Node | Site | First capture | Last capture | Files |
|---|---|---|---|---|
| `edu_ucla` | University of California, Los Angeles, USA | 2023-04-19 | 2026-12-08 | 1,327 |
| `edu_wustl` | Washington University in St. Louis, USA | 2023-04-19 | 2026-12-08 | 1,319 |
| `edu_arizona` | University of Arizona, USA | 2023-05-27 | 2026-12-08 | 1,280 |
| `br_ufba` | Federal University of Bahia, Brazil | 2023-10-18 | 2026-12-08 | 1,147 |
| `jp_waseda` | Waseda University, Japan | 2023-10-18 | 2026-12-08 | 1,144 |
| `pt_uminho` | University of Minho, Portugal | 2023-10-18 | 2026-12-08 | 1,137 |
| `gr_edu_mmlab2` | Athens University of Economics and Business, Greece | 2023-10-18 | 2026-12-08 | 1,106 |
| `gr_edu_mmlab1` | Athens University of Economics and Business, Greece | 2023-10-18 | 2026-12-08 | 1,102 |
| `it_afasystems` | Afa Systems, Italy | 2023-10-18 | 2026-12-08 | 1,072 |
| `es_urjc` | Universidad Rey Juan Carlos, Spain | 2024-02-08 | 2026-12-08 | 1,031 |
| `nl_delft` | Delft University of Technology, Netherlands | 2024-01-27 | 2026-10-06 | 967 |
| `uk_ac_qub` | Queen's University Belfast, UK | 2023-10-17 | 2026-12-08 | 944 |
| `in_ac_iiith` | IIIT Hyderabad, India | 2023-10-18 | 2026-12-08 | 903 |
| `ndn-external-gw` |  | 2023-10-18 | 2026-12-08 | 797 |
| `nl_tno` | TNO, Netherlands | 2023-10-18 | 2026-01-20 | 786 |
| `jp_ac_osaka-u` | Osaka University, Japan | 2023-10-18 | 2025-09-07 | 682 |
| `titan` | University of Memphis, USA | 2025-02-10 | 2026-12-08 | 666 |
| `VM-0-5-ubuntu` |  | 2025-02-11 | 2026-12-08 | 665 |
| `VM-0-9-ubuntu` |  | 2025-02-11 | 2026-12-08 | 665 |
| `edu_memphis` | University of Memphis, USA | 2023-05-27 | 2024-06-01 | 364 |
| `edu_neu` | Northeastern University, USA | 2024-02-08 | 2025-05-14 | 360 |
| `ch_unibe` | University of Bern, Switzerland | 2023-10-18 | 2024-06-15 | 242 |
| `yehlab-2` |  | 2024-01-27 | 2026-08-02 | 190 |
| `insula` |  | 2023-10-18 | 2024-02-07 | 113 |
| `it_unipd` | University of Padua, Italy | 2023-10-18 | 2024-01-05 | 80 |
| `ndntestbed` | IIIT Hyderabad, India | 2024-01-05 | 2024-02-07 | 34 |

## File names

`<node>-<date>T<time>Z.pcapng.zst`. Some file names start with `output-`.
A few large captures from 2024-12-20 are split into parts (`.zst.00`, `.zst.01`, ...). Join the parts in order before decompressing.

## Testbed topology

The topology changes over time, so the [current topology](http://ndndemo.arl.wustl.edu) may differ from the one during a capture. Snapshots from the first capture period:

- Topology: https://web.archive.org/web/20230328053047/http://ndndemo.arl.wustl.edu
- JSON: https://web.archive.org/web/20230328050116id_/https://ndndemo.arl.wustl.edu/testbed-nodes.json

Maintained by the [NGIN Lab](https://tntech-ngin.net/) at Tennessee Tech. Dataset page: https://tntech-ngin.net/datasets/ndn-traffic-traces/

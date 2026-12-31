# CHUNKS_MANIFEST · givegpt.rar · base64 分块（11 块）

**目标文件**：`givegpt.rar`，61261 字节，SHA-256 `295517f395c7a436890445fede976cf2e2f664df136590e6972711e9c80b22b5`。
**拼法**：按 part01 → part11 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 81684 个字符的 base64 串；`base64.b64decode(...)` 后应为 61261 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `c471e961eb51c63eea11a5f4b5088247b1bac92a5cac8ff80f887cb9e5881a95` | 6000 | `2cf2d2b5897dc8632f28ea0f142b0f7cce3d685e62c0484494fac55e87e1b266` |
| `part02.txt` | 8000 | `c21f1ba0ba94d1312f8950f59e673d13f62136b339bee6702a09aa6368ab6c3a` | 6000 | `89afc8d3315875db5274d004a59266d36d85688bb5b8ee500fc77fa016e7fbc5` |
| `part03.txt` | 8000 | `34d491bbb4891b3955fd31d8e23a018b894a079a778b46939e7493040018caf6` | 6000 | `1009337cddad0bad9abf491fb0c49125ee33f2b7856d9e99f60348db039feec6` |
| `part04.txt` | 8000 | `3b1f021fd14cafa3b58d9cebe28e3487b078f5b97dde822049b5c312ffd4d934` | 6000 | `2778f1e09f7adb6f0c15e082ea60e708e655839e13ef654dc2ad4f1df48dc56b` |
| `part05.txt` | 8000 | `78f725b220f8186d5f045d48c487a6422fb30d680b9c77cd44b1ba0db05e7a9f` | 6000 | `271283a042ef471e445cc584d0c8ef7b4471422d167405213fec4b3dbca51e42` |
| `part06.txt` | 8000 | `74cc785439600de837bdc9eebd02c88d1265431a6164d389c95c9d2e0984eb70` | 6000 | `61ee5054448ba437cdd5cf071536ea87a964bad514e62065ca267be1e85987d5` |
| `part07.txt` | 8000 | `c77a93dda2e8ef06a4a5bea4f2cbf52540fd10cace0ad5921d555e000e20463d` | 6000 | `5168c1991e0ae559d17ea6c9b1a9239036788e9adffdd635b914fcbbc72f6466` |
| `part08.txt` | 8000 | `b176f6c1ed3af0ea3c026f8579b6a58a61b789759d17dc714eacbd4d325ffcf3` | 6000 | `96cbf5a3a20e0c2d03441948fb09888cbb072a10eb689f2418bd13a5cfcf06f8` |
| `part09.txt` | 8000 | `f9cd51da4b1ed9b8687951e33ba68a9543a0e539920b54469f3c3c8fb904ffe8` | 6000 | `eeae2a2303dfb2856c6beebafb3229b7a88dd9528196fe993d90129d03ae91d8` |
| `part10.txt` | 8000 | `403b8eefef0b51fcae145993bb359cf642efd681d46c6f78a4f8affed896dea9` | 6000 | `6beac27c5daba765b7ac2f189265db7913a5bb1907f1633bcaa89ca506200a19` |
| `part11.txt` | 1684 | `b025ec37c1bac6f1ac943042d643324c7a1b2a3016b330202ee24b03e132995e` | 1261 | `d48ca816238f7dc2f00c0fbe418b4532bc5562aba51915d110b0c10486f694ff` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "c471e961eb51c63eea11a5f4b5088247b1bac92a5cac8ff80f887cb9e5881a95", "decoded_bytes": 6000, "decoded_sha256": "2cf2d2b5897dc8632f28ea0f142b0f7cce3d685e62c0484494fac55e87e1b266"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "c21f1ba0ba94d1312f8950f59e673d13f62136b339bee6702a09aa6368ab6c3a", "decoded_bytes": 6000, "decoded_sha256": "89afc8d3315875db5274d004a59266d36d85688bb5b8ee500fc77fa016e7fbc5"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "34d491bbb4891b3955fd31d8e23a018b894a079a778b46939e7493040018caf6", "decoded_bytes": 6000, "decoded_sha256": "1009337cddad0bad9abf491fb0c49125ee33f2b7856d9e99f60348db039feec6"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "3b1f021fd14cafa3b58d9cebe28e3487b078f5b97dde822049b5c312ffd4d934", "decoded_bytes": 6000, "decoded_sha256": "2778f1e09f7adb6f0c15e082ea60e708e655839e13ef654dc2ad4f1df48dc56b"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "78f725b220f8186d5f045d48c487a6422fb30d680b9c77cd44b1ba0db05e7a9f", "decoded_bytes": 6000, "decoded_sha256": "271283a042ef471e445cc584d0c8ef7b4471422d167405213fec4b3dbca51e42"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "74cc785439600de837bdc9eebd02c88d1265431a6164d389c95c9d2e0984eb70", "decoded_bytes": 6000, "decoded_sha256": "61ee5054448ba437cdd5cf071536ea87a964bad514e62065ca267be1e85987d5"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "c77a93dda2e8ef06a4a5bea4f2cbf52540fd10cace0ad5921d555e000e20463d", "decoded_bytes": 6000, "decoded_sha256": "5168c1991e0ae559d17ea6c9b1a9239036788e9adffdd635b914fcbbc72f6466"}, {"part": "part08.txt", "chars": 8000, "text_sha256": "b176f6c1ed3af0ea3c026f8579b6a58a61b789759d17dc714eacbd4d325ffcf3", "decoded_bytes": 6000, "decoded_sha256": "96cbf5a3a20e0c2d03441948fb09888cbb072a10eb689f2418bd13a5cfcf06f8"}, {"part": "part09.txt", "chars": 8000, "text_sha256": "f9cd51da4b1ed9b8687951e33ba68a9543a0e539920b54469f3c3c8fb904ffe8", "decoded_bytes": 6000, "decoded_sha256": "eeae2a2303dfb2856c6beebafb3229b7a88dd9528196fe993d90129d03ae91d8"}, {"part": "part10.txt", "chars": 8000, "text_sha256": "403b8eefef0b51fcae145993bb359cf642efd681d46c6f78a4f8affed896dea9", "decoded_bytes": 6000, "decoded_sha256": "6beac27c5daba765b7ac2f189265db7913a5bb1907f1633bcaa89ca506200a19"}, {"part": "part11.txt", "chars": 1684, "text_sha256": "b025ec37c1bac6f1ac943042d643324c7a1b2a3016b330202ee24b03e132995e", "decoded_bytes": 1261, "decoded_sha256": "d48ca816238f7dc2f00c0fbe418b4532bc5562aba51915d110b0c10486f694ff"}]
```


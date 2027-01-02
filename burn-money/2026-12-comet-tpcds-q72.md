# Apache DataFusion Comet 單機效能：TPC-DS Q72 與 128 slots

1. **要解決什麼問題**
   - [Apache DataFusion Comet](https://github.com/apache/datafusion-comet) 用 Rust 寫的 DataFusion 執行 Spark 的部分運算，我們用 Spark 4.1.4 在單機跑 TPC-DS SF1000（約 1 TB）103 題，比較開和不開 Comet，看到兩個現象
   - Q72 開 Comet 後反而慢一倍：64 slots 時 Comet main 要 96 s，Spark 只要 47 s（upstream 也有記錄，見 [Comet #4614](https://github.com/apache/datafusion-comet/issues/4614)）
   - slot 是同時執行的 task 數，64 開到 128 slots（加上 SMT）後，Comet main 總時間增加 31%，Spark 幾乎不變，Comet 原本比 Spark 少花 26% 時間，只剩 0.6%
2. **為什麼這個問題有價值**
   - Comet 本來主打不用改 code 就讓 Spark 變快，但有查詢慢一倍、多開 task 反而變慢，會影響使用者是否採用
   - 其他人也觀察到：[AWS Data on EKS 的 TPC-DS 3TB benchmark](https://awslabs.github.io/data-on-eks/docs/benchmarks/spark-datafusion-comet-benchmark#tpc-ds-3tb-benchmark-results) 中，同樣是 Spark 3.5.8，開 Comet 1.0.0 的 Q72 要 134.1 s，不開只要 55.5 s
   - upstream 也在處理：[DataFusion #27278](https://github.com/apache/datafusion/pull/27278) 已合併，10 TB 上 Q72 從 380 s 降到 207 s，仍比 Spark 的 135 s 慢，[#27928](https://github.com/apache/datafusion/pull/27928) 和 [Comet #8045](https://github.com/apache/datafusion-comet/pull/8045) 仍在進行中
3. **用了什麼解法、什麼設備、大概花了多少錢**
   - 設備：GCP n2-standard-128（Intel Xeon，128 vCPU、503 GiB），花費 US$248.87，補充實驗用 32 核的 AMD Threadripper PRO 9975WX
   - Q72 的瓶頸是 `catalog_sales` 和 `inventory` 的 sort-merge join：兩邊都要先排序，join 條件含 `inv_quantity_on_hand < cs_quantity`
   - 我們在排序前加兩個 filter，讓一定用不到的 row 不進排序（[PR #8068](https://github.com/apache/datafusion-comet/pull/8068)、[issue #8070](https://github.com/apache/datafusion-comet/issues/8070)）
     - 用上層 hash join 已有的 key filter，提前過濾 `catalog_sales`
     - 先算出 `cs_quantity` 的最大值，`inventory` 中庫存量不小於它的 row 不可能匹配，直接過濾
   - 128 slots 的問題在記憶體：DataFusion 幾乎每次申請或釋放記憶體都經 JNI 呼叫 Spark，而 Spark 端只有一把 lock，task 多就互相等待
   - 證據：q17 在 Xeon 128 slots 要 65 s，同一版改用不經 Spark 記憶體管理的 on-heap 模式只要 13 s
   - 解法是一次向 Spark 申請一整塊（例如 8 MiB），用完再申請（[draft PR #8069](https://github.com/apache/datafusion-comet/pull/8069)），在 Threadripper 跑六題，JNI 申請次數從 3,270 萬降到 14 萬（#8069 第一版）
   - 過程中另外發現一個 race bug（[#8066](https://github.com/apache/datafusion-comet/issues/8066)，修正在 [#8067](https://github.com/apache/datafusion-comet/pull/8067)）
4. **結論：兩個問題都有改善，但記憶體仍有問題，也尚未合入 upstream**
   - Q72（Xeon 64 slots，早期 filter patch）：96 s → 36 s，比 Spark 少花 23% 時間，只套兩個 DataFusion 修正是 54 s，兩者一起仍是 36 s
   - 128 slots（Xeon，早期 chunk patch）：兩邊都成功的 102 題，128 slots 比 64 slots 少花 3% 時間，不再變慢，但這版有記憶體洩漏警告，修正版還沒跑完整 103 題
   - PR 本身在 Threadripper 64 slots 與較新的 Comet main 比較：#8068 讓 Q72 少 52.5%，#8069 設 8 MiB 讓六題合計少 33.9%，兩者預設都關閉
   - 結果逐個與 Spark 比對（量法見 [method.md](https://github.com/rich7420/comet-bench/blob/main/docs/method.md)），成功的題目除了 q65 都相同，q65 是排序同分，補完整排序重跑後一致（早期 chunk 版沒重跑）
   - 尚未解決：早期 chunk 版讓 q14 更吃記憶體（[q14 實測](https://github.com/rich7420/comet-bench/blob/main/results/q14-threadripper.md)），Xeon 上 SMT 的改善在 Threadripper 沒有重現（[slots 實測](https://github.com/rich7420/comet-bench/blob/main/results/slots-threadripper.md)）
5. **後續或待辦事項**
   - 等 #8067、#8068 review，#8069 等 [#5383](https://github.com/apache/datafusion-comet/issues/5383) 討論設計（曾因優先度低被關閉，已請求重開），若 Comet 自己的 sort-merge join 成為預設，#8068 需跟著調整
   - 下一次申請還可以跑：#8069 的 128 slots、完整 103 題和 q14，SF3000，cluster

## 參考連結

- 數據與程式：[comet-bench](https://github.com/rich7420/comet-bench)，怎麼重跑寫在 README，量法在 [method.md](https://github.com/rich7420/comet-bench/blob/main/docs/method.md)
  - 結果頁：[103 題](https://github.com/rich7420/comet-bench/blob/main/results/103-queries.md)、[Q72 與 DataFusion join 修正](https://github.com/rich7420/comet-bench/blob/main/results/q72-datafusion-joins.md)、[Spark 記憶體呼叫](https://github.com/rich7420/comet-bench/blob/main/results/memory-manager-calls.md)、[q14](https://github.com/rich7420/comet-bench/blob/main/results/q14-threadripper.md)、[#8068 實測](https://github.com/rich7420/comet-bench/blob/main/results/pr-8068-threadripper.md)、[#8069 實測](https://github.com/rich7420/comet-bench/blob/main/results/pr-8069-threadripper.md)
  - Xeon 逐次執行紀錄：[103 題](https://github.com/rich7420/comet-bench/blob/main/results/103-queries-times.tsv)、[Q72、Q95、Q50](https://github.com/rich7420/comet-bench/blob/main/results/q72-xeon-passes.tsv)
- 其他 benchmark：[AWS Data on EKS 的 TPC-DS 3TB 結果](https://awslabs.github.io/data-on-eks/docs/benchmarks/spark-datafusion-comet-benchmark#tpc-ds-3tb-benchmark-results)、[Comet 官方的 TPC-DS 結果](https://datafusion.apache.org/comet/contributor-guide/benchmark-results/tpc-ds.html)
- Q72 相關：[Comet #4614](https://github.com/apache/datafusion-comet/issues/4614)、[DataFusion #27278](https://github.com/apache/datafusion/pull/27278)、[DataFusion #27928](https://github.com/apache/datafusion/pull/27928)、[Comet #8045](https://github.com/apache/datafusion-comet/pull/8045)、我們的 [issue #8070](https://github.com/apache/datafusion-comet/issues/8070) 和 [PR #8068](https://github.com/apache/datafusion-comet/pull/8068)
- 記憶體相關：[Comet #5383](https://github.com/apache/datafusion-comet/issues/5383)、[Comet 的 memory tuning 說明](https://datafusion.apache.org/comet/user-guide/latest/tuning/memory.html)、[Spark 的 memory management 說明](https://spark.apache.org/docs/latest/tuning.html#memory-management-overview)、我們的 [draft PR #8069](https://github.com/apache/datafusion-comet/pull/8069)
- race bug：[issue #8066](https://github.com/apache/datafusion-comet/issues/8066)、[PR #8067](https://github.com/apache/datafusion-comet/pull/8067)
- 資料用 [TPC-DS](https://www.tpc.org/tpcds/) v4 的產生器生成，查詢用公開的 Spark 移植版，這些不是正式的 TPC-DS benchmark 結果

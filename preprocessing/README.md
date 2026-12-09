# 泛基因组共享预处理

这个 pipeline 从原始区域或全基因组 GFA 和相位 VCF 生成公共图坐标、样本路径、锚点、DUP 候选和跨样本的 pairwise 区域对应。可以先单独运行，也可以由下游调用。原始输入的相对路径以 YAML 所在目录为准。使用本目录的 `config.example.yaml` 模板，指定 `input_mode: raw`、参考、GFA、VCF、样本表和染色体表。区域分析的范围由所用 GFA 和染色体表决定。

## 单独运行

进入 `00_Pan-Preprocessing` 目录，复制本目录的 YAML 模板，填写参考和输入路径。相对路径以 YAML 文件所在目录为准，`output_dir` 指定本次结果目录。

```bash
conda activate com_decom
cp config.example.yaml config.yaml
# Edit config.yaml to point to your input files.
snakemake -s Snakefile all --configfile config.yaml --cores 80 --rerun-incomplete
```

把 `all` 换成 `te_inputs` 或 `tr_inputs` 可得到相同的公共图产物。`sd_inputs` 还生成逐染色体 SD 需要的 `geno.vcf`、`reg.vcf`、`reg.vcfcor` 和 `headern`。`bubble_inputs` 还生成逐染色体 VCF。可加 `--dry-run` 查看调度。只想补跑 pairwise 时，可指定 `pairwise_inputs`，并使用已有的 `output_dir`。

| 产物 | 用途 |
| --- | --- |
| `graph_preprocess.json` | 公共产物清单，记录原始输入、坐标目录、节点库、锚点和 DUP 目录 |
| `preprocess/01_preproc/cor_name.bed` | 样本名称与图路径键 |
| `preprocess/01_preproc/Wpath/`、`spli_reg/`、`cor_window.bed` | 样本 W 路径、参考节点坐标及窗口 |
| `preprocess/01_preproc/conti_path/` | 参考与样本路径的对应关系；`al.can.pos.ori` 保留实际图路径区间 |
| `preprocess/01_preproc/seg_db/` | 节点序列 LMDB |
| `graph_anchor/{chr}/`、`anchor_by_sample/{sample}/{chr}.bed` | 按染色体或样本读取的 graph anchor |
| `dup/{sample}.all_dup_regions.tsv` | 样本 DUP 候选区间 |
| `pairwise/region_pairs_by_sample/*.tsv` | 用 `al.can.pos` 和 graph anchors 生成的逐样本区域配对，包含两个方向及两侧样本坐标 |
| `pairwise/pairwise.complete.json` | 配对产物清单，登记已生成的逐样本配对表 |

## 输入文件格式

以下示例对应 HPRC2 chr10 前 25 Mb。模板里的文件名可以改成自己的。括号内是 nimbus 上的真实示例路径。

| YAML 字段 | 文件格式和用途 |
| --- | --- |
| `inputs.graph_gfa` | 区域或全基因组的文本 GFA。节点和样本路径用来建立图坐标与节点序列数据库。 |
| `inputs.vcf` | 与 GFA 同图版本、同参考坐标的相位 VCF，可用 `.vcf` 或 `.vcf.gz`。SD 用它生成单倍型基因型表。 |
| `inputs.samples` | 带表头的 TSV，定义样本名、GFA 路径键和参考样本。 |
| `inputs.chromosomes` | 带表头的 TSV，指定需要处理的参考染色体，并可映射到 VCF 的 contig 名。 |
| `inputs.regions_bed` | 可选的三列 BED，指定参考窗口生成范围。 |
| `inputs.centromeres` | 可选的三列 BED，提供所选染色体的着丝粒区间。 |

### 图和相位变异

- **`graph.gfa`** 包含数字节点 ID 的 `S` 记录和样本的 `W` 记录。节点必须带实际序列。W 行的 genome 和 haplotype 必须能和样本表匹配。每条选中的参考染色体需要一条从坐标 0 开始、终点为数字的参考 W 路径。（`/home/jmhan/project/APG/github/07_BUBBLE/pipeline/examples/hprc2_chr10_25M/data/graph.gfa`）
- **`variants.vcf.gz`** 使用标准 VCF 表头。样本列的 `FORMAT` 包含 `GT`，例如 `0|1`，左右分别是两个相位单倍型。SD 转换按样本表的 genome 和 haplotype 拆分基因型。VCF 的染色体名对应染色体表中的 `vcf_chrom`。（`/home/jmhan/project/APG/github/07_BUBBLE/pipeline/examples/hprc2_chr10_25M/data/variants.vcf.gz`）

### 样本表和染色体表

**`samples.tsv`**（`/home/jmhan/project/APG/github/07_BUBBLE/pipeline/examples/hprc2_chr10_25M/samples.tsv`）

```tsv
sample	individual	genome	haplotype	role
CHM13	CHM13	CHM13	0	reference
GRCh38	GRCh38	GRCh38	0	sample
HG00097_hap1	HG00097	HG00097	1	sample
HG00097_hap2	HG00097	HG00097	2	sample
```

- `sample` 是输出使用的样本名。例如，同一个个体的两个单倍型使用两个独立样本名。
- `genome` 和 `haplotype` 对应 GFA W 行的 genome 和 haplotype，组成唯一的图路径键。
- `individual` 是可选的个体名，省略时使用 `genome`。
- `role` 填 `reference` 或 `sample`。参考行必须唯一，且其 genome、haplotype 与 YAML 里的 `reference` 一致。

**`chromosomes.tsv`**（`/home/jmhan/project/APG/github/07_BUBBLE/pipeline/examples/hprc2_chr10_25M/chromosomes.tsv`）

```tsv
chrom	vcf_chrom
chr10	chr10
```

`chrom` 对应 GFA 的参考 W 路径 contig 名。省略 `vcf_chrom` 时，默认在 VCF 中查找同名 contig。

### 可选区域文件

两个 BED 均按染色体、起点、终点三列填写，使用 **0-based 半开区间**，数据行无需表头。

- **`targets.bed`** 示例行是 `chr10<TAB>0<TAB>25000000`，表示 chr10 前 25 Mb。它约束参考窗口的生成范围。区域运行时请同时提供符合范围的 GFA 和 VCF，因为这张表只控制窗口。（`/home/jmhan/project/APG/github/07_BUBBLE/pipeline/examples/hprc2_chr10_25M/data/targets.bed`）
- **`centromeres.bed`** 示例行是 `chr10<TAB>38527423<TAB>42525470`。提供此文件时，每条选中的染色体需要且只能有一条有效区间。（`/home/jmhan/project/APG/github/07_BUBBLE/pipeline/examples/hprc2_chr10_25M/data/centromeres.bed`）

### 原始 FASTA（下游 SD 输入）

公共预处理直接从 GFA 的 `S` 记录读取节点序列，并据此构建 `seg_db`，所以公共预处理的 YAML 没有单独的 FASTA 路径。

SD 后续提取区间和运行序列比对时，需要每个样本的组装 FASTA 和对应的 `.fai`。文件名使用 `samples.tsv` 的 `sample` 列，例如 `CHM13.fa`、`CHM13.fa.fai`、`NA18906_mat.fa` 和 `NA18906_mat.fa.fai`。FASTA 的 contig 名和坐标需与样本图路径对应。区域分析可直接从原始组装 FASTA 按坐标取序列。

在 SD 配置里将 `fasta_dir` 指向这些文件所在的目录，并让 `discovery.config.data_dir/FA` 指向同一目录。（`/home/jmhan/project/HPRC_v2/run_decom/data/FA/`）

## TE 调用

TE 已接入这个独立入口。用原区域 YAML 启动，打开 `shared_backend=pan`。下面示例用单独的 `work_dir` 保存 TE 结果：

```bash
cd /home/jmhan/project/APG/github/06_Pan-TE_RUN/pipeline

snakemake -s workflow/regional.smk \
  --configfile config/regional.HPRC2.chr10_25M.yaml \
  --cores 80 --rerun-incomplete \
  --config shared_backend=pan shared_mode=auto \
  shared_output_dir=/tmp/pan-preprocess-chr10-25M \
  work_dir=/tmp/te-with-shared-preprocess-chr10-25M
```

如果已经单独跑完同一套预处理，把 `shared_mode=auto` 改成 `shared_mode=existing`，并继续指定相同的 `shared_output_dir`。TE 会读取已有的 `graph_preprocess.json`、DUP 候选和 pairwise 表，然后执行 TE 专用的 DUP RepeatMasker 和后续分析。已有区域配置默认仍走旧入口。

## 供 SD、TR、BUBBLE 使用

下游可以先调用上面的公共入口，再把自身配置的路径指向产物清单和所需文件。SD 使用 `sd_inputs` 及锚点，TR 使用路径、坐标和锚点，BUBBLE 使用 `bubble_inputs` 的窗口、候选区间、样本路径与逐染色体 VCF。各分析流程仍需各自的专用输入。SD 区域配置使用本轮的 `pairwise/region_pairs_by_sample/`。从头运行时，SD 等待 `sd_inputs` 生成配对表。使用已有区域预处理时，SD 可通过 `shared_pairwise_config` 指向公共预处理的 `inputs.json`，按需补跑 `pairwise_inputs`。TR 和 BUBBLE 的主入口尚未切换到此清单。

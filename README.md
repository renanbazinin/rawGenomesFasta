# Raw Genomes FASTA Files

This repository contains raw genome FASTA files for comparative genomics analysis between **Gorilla** and **Homo sapiens** (Human).

## 📋 Recommended Comparisons

### Primary Comparison (High Alignment Quality)

| Gorilla | Human | Description |
|---------|-------|-------------|
| `Gorilla_NHGRI_mGorGor1-v2.1_pri,.fasta` | `Homo sapiens_GRCh38.p14.fasta` | **Chromosome 12 (Gorilla) vs Chromosome 2 (Human)** — These sequences show strong evolutionary alignment due to the well-documented chromosome fusion event in human evolution. |

> **💡 Recommendation:** Start with this pair for the best alignment results. Human chromosome 2 is the result of a fusion of two ancestral chromosomes that remained separate in other great apes. Gorilla chromosome 12 is one of the homologous chromosomes.

---

### Smaller Chromosome Comparison (Partial Alignment)

| Gorilla | Human | Description |
|---------|-------|-------------|
| `gorrila23.fasta` | `homo21.fasta` | **Chromosome 23 (Gorilla) vs Chromosome 21 (Human)** — These can be compared as smaller, related sequences. Note: alignment may not be perfect due to evolutionary divergence. |

> **⚠️ Note:** This comparison is useful for studying smaller regions but expect imperfect alignment due to accumulated mutations over evolutionary time.

---

### Mitochondrial DNA (Sanity Check)

| Gorilla | Human | Description |
|---------|-------|-------------|
| `gorillaMT.fasta` | `homoMT.fasta` | **Mitochondrial DNA** — Small (~16.5 kb) circular genome. Ideal for quick sanity checks and validating your alignment pipeline. |

> **✅ Use Case:** Mitochondrial DNA is compact and highly conserved, making it perfect for testing alignment tools and verifying your workflow before running on larger chromosomes.

---

## 📁 File Structure

```
rawGenomesFasta/
├── Gorilla/
│   ├── Gorilla_NHGRI_mGorGor1-v2.1_pri,.fasta  (~141 MB) - Chromosome 12
│   ├── gorrila23.fasta                          (~53 MB)  - Chromosome 23
│   └── gorillaMT.fasta                          (~16 KB)  - Mitochondrial DNA
├── Human/
│   ├── Homo sapiens_GRCh38.p14.fasta            (~234 MB) - Chromosome 2
│   ├── homo21.fasta                             (~45 MB)  - Chromosome 21
│   └── homoMT.fasta                             (~16 KB)  - Mitochondrial DNA
└── README.md
```

## 🔬 Quick Start Guide

1. **Validate your pipeline** — Run alignment on the MT (mitochondrial) files first
2. **Primary analysis** — Compare Gorilla chromosome 12 with Human chromosome 2
3. **Extended analysis** — Compare smaller chromosomes (23 vs 21) for additional insights

## ⚙️ Requirements

This repository uses **Git LFS** (Large File Storage) for the FASTA files. Make sure to install Git LFS before cloning:

```bash
git lfs install
git clone https://github.com/renanbazinin/rawGenomesFasta.git
```

## 📚 References

- [NHGRI Gorilla Genome Assembly](https://www.ncbi.nlm.nih.gov/assembly/GCF_029281585.1/)
- [GRCh38.p14 Human Reference Genome](https://www.ncbi.nlm.nih.gov/assembly/GCF_000001405.40/)

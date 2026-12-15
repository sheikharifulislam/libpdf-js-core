# Benchmark Report

> Generated on 2026-12-15 at 00:41:47 UTC
>
> System: linux | Intel(R) Xeon(R) 6975P-C (4 cores) | 15GB RAM | Bun 1.4.5

---

## Contents

- [Comparison](#comparison)
- [Copying](#copying)
- [Drawing](#drawing)
- [Forms](#forms)
- [Loading](#loading)
- [Saving](#saving)
- [Splitting](#splitting)

## Comparison

### Load PDF

| Benchmark | ops/sec |     Mean |      p99 |    RME | Samples |
| :-------- | ------: | -------: | -------: | -----: | ------: |
| libpdf    |    92.1 |  10.86ms |  14.31ms | ±3.06% |      47 |
| pdf-lib   |     5.2 | 190.85ms | 195.50ms | ±1.05% |      10 |

- **libpdf** is 17.58x faster than pdf-lib

### Create blank PDF

| Benchmark | ops/sec |  Mean |    p99 |    RME | Samples |
| :-------- | ------: | ----: | -----: | -----: | ------: |
| libpdf    |   13.3K |  75us |  399us | ±5.69% |   6,630 |
| pdf-lib   |    3.3K | 306us | 1.94ms | ±6.90% |   1,633 |

- **libpdf** is 4.06x faster than pdf-lib

### Add 10 pages

| Benchmark | ops/sec |  Mean |    p99 |    RME | Samples |
| :-------- | ------: | ----: | -----: | -----: | ------: |
| libpdf    |    8.3K | 120us |  257us | ±1.41% |   4,158 |
| pdf-lib   |    2.4K | 421us | 1.98ms | ±7.18% |   1,187 |

- **libpdf** is 3.50x faster than pdf-lib

### Draw 50 rectangles

| Benchmark | ops/sec |   Mean |     p99 |     RME | Samples |
| :-------- | ------: | -----: | ------: | ------: | ------: |
| pdf-lib   |    1.0K |  979us |  4.42ms |  ±5.73% |     511 |
| libpdf    |   155.9 | 6.41ms | 17.69ms | ±14.63% |      79 |

- **pdf-lib** is 6.55x faster than libpdf

### Load and save PDF

| Benchmark | ops/sec |     Mean |      p99 |    RME | Samples |
| :-------- | ------: | -------: | -------: | -----: | ------: |
| libpdf    |    94.7 |  10.56ms |  14.28ms | ±2.84% |      48 |
| pdf-lib   |     3.6 | 276.13ms | 286.92ms | ±2.60% |      10 |

- **libpdf** is 26.15x faster than pdf-lib

### Load, modify, and save PDF

| Benchmark | ops/sec |     Mean |      p99 |    RME | Samples |
| :-------- | ------: | -------: | -------: | -----: | ------: |
| libpdf    |    37.9 |  26.41ms |  33.85ms | ±6.52% |      19 |
| pdf-lib   |     3.7 | 272.20ms | 279.29ms | ±1.21% |      10 |

- **libpdf** is 10.31x faster than pdf-lib

### Extract single page from 100-page PDF

| Benchmark | ops/sec |   Mean |     p99 |    RME | Samples |
| :-------- | ------: | -----: | ------: | -----: | ------: |
| libpdf    |   265.3 | 3.77ms |  6.10ms | ±2.86% |     133 |
| pdf-lib   |   135.0 | 7.41ms | 10.75ms | ±2.84% |      68 |

- **libpdf** is 1.97x faster than pdf-lib

### Split 100-page PDF into single-page PDFs

| Benchmark | ops/sec |    Mean |     p99 |     RME | Samples |
| :-------- | ------: | ------: | ------: | ------: | ------: |
| pdf-lib   |    15.6 | 63.93ms | 80.98ms | ±15.74% |       9 |
| libpdf    |    13.8 | 72.72ms | 83.68ms |  ±6.57% |       7 |

- **pdf-lib** is 1.14x faster than libpdf

### Split 2000-page PDF into single-page PDFs (0.9MB)

| Benchmark | ops/sec |  Mean |   p99 |    RME | Samples |
| :-------- | ------: | ----: | ----: | -----: | ------: |
| pdf-lib   |   0.842 | 1.19s | 1.19s | ±0.00% |       1 |
| libpdf    |   0.747 | 1.34s | 1.34s | ±0.00% |       1 |

- **pdf-lib** is 1.13x faster than libpdf

### Copy 10 pages between documents

| Benchmark | ops/sec |    Mean |     p99 |     RME | Samples |
| :-------- | ------: | ------: | ------: | ------: | ------: |
| libpdf    |   124.7 |  8.02ms | 18.45ms | ±11.49% |      64 |
| pdf-lib   |    98.9 | 10.11ms | 14.29ms |  ±2.67% |      50 |

- **libpdf** is 1.26x faster than pdf-lib

### Merge 2 x 100-page PDFs

| Benchmark | ops/sec |    Mean |     p99 |    RME | Samples |
| :-------- | ------: | ------: | ------: | -----: | ------: |
| pdf-lib   |    20.5 | 48.78ms | 52.64ms | ±2.18% |      11 |
| libpdf    |    13.9 | 72.14ms | 72.99ms | ±0.99% |       7 |

- **pdf-lib** is 1.48x faster than libpdf

## Copying

### Copy pages between documents

| Benchmark                       | ops/sec |    Mean |     p99 |    RME | Samples |
| :------------------------------ | ------: | ------: | ------: | -----: | ------: |
| copy 1 page                     |    1.2K |   804us |  1.74ms | ±2.25% |     622 |
| copy 10 pages from 100-page PDF |   138.1 |  7.24ms | 15.99ms | ±8.94% |      70 |
| copy all 100 pages              |    28.3 | 35.39ms | 41.09ms | ±2.75% |      15 |

- **copy 1 page** is 9.01x faster than copy 10 pages from 100-page PDF
- **copy 1 page** is 44.02x faster than copy all 100 pages

### Duplicate pages within same document

| Benchmark                                 | ops/sec |  Mean |    p99 |    RME | Samples |
| :---------------------------------------- | ------: | ----: | -----: | -----: | ------: |
| duplicate page 0                          |    1.2K | 816us | 1.77ms | ±2.29% |     613 |
| duplicate all pages (double the document) |    1.2K | 818us | 1.78ms | ±2.38% |     611 |

- **duplicate page 0** is 1.00x faster than duplicate all pages (double the document)

### Merge PDFs

| Benchmark               | ops/sec |    Mean |     p99 |    RME | Samples |
| :---------------------- | ------: | ------: | ------: | -----: | ------: |
| merge 2 small PDFs      |   777.8 |  1.29ms |  3.00ms | ±2.81% |     389 |
| merge 10 small PDFs     |   149.6 |  6.68ms | 14.73ms | ±5.17% |      75 |
| merge 2 x 100-page PDFs |    15.6 | 64.14ms | 68.39ms | ±4.32% |       8 |

- **merge 2 small PDFs** is 5.20x faster than merge 10 small PDFs
- **merge 2 small PDFs** is 49.89x faster than merge 2 x 100-page PDFs

## Drawing

| Benchmark                           | ops/sec |    Mean |     p99 |    RME | Samples |
| :---------------------------------- | ------: | ------: | ------: | -----: | ------: |
| draw 100 lines                      |   113.5 |  8.81ms | 14.19ms | ±9.72% |      57 |
| draw 100 rectangles                 |    91.9 | 10.89ms | 17.13ms | ±9.25% |      46 |
| draw 100 text lines (standard font) |    81.1 | 12.33ms | 18.11ms | ±8.88% |      41 |
| draw 100 circles                    |    80.9 | 12.36ms | 18.72ms | ±9.36% |      41 |
| create 10 pages with mixed content  |    55.3 | 18.09ms | 21.44ms | ±6.62% |      28 |

- **draw 100 lines** is 1.24x faster than draw 100 rectangles
- **draw 100 lines** is 1.40x faster than draw 100 text lines (standard font)
- **draw 100 lines** is 1.40x faster than draw 100 circles
- **draw 100 lines** is 2.05x faster than create 10 pages with mixed content

## Forms

| Benchmark         | ops/sec |    Mean |     p99 |    RME | Samples |
| :---------------- | ------: | ------: | ------: | -----: | ------: |
| read field values |   410.7 |  2.44ms |  4.74ms | ±3.26% |     206 |
| get form fields   |   389.9 |  2.57ms |  5.27ms | ±5.04% |     195 |
| flatten form      |   102.4 |  9.77ms | 15.66ms | ±5.46% |      52 |
| fill text fields  |    78.3 | 12.77ms | 19.17ms | ±6.20% |      40 |

- **read field values** is 1.05x faster than get form fields
- **read field values** is 4.01x faster than flatten form
- **read field values** is 5.24x faster than fill text fields

## Loading

| Benchmark              | ops/sec |    Mean |     p99 |    RME | Samples |
| :--------------------- | ------: | ------: | ------: | -----: | ------: |
| load small PDF (888B)  |   21.1K |    47us |   102us | ±3.74% |  10,566 |
| load medium PDF (19KB) |   14.8K |    68us |   134us | ±1.26% |   7,379 |
| load form PDF (116KB)  |    1.0K |   996us |  2.22ms | ±1.94% |     503 |
| load heavy PDF (2.0MB) |    95.5 | 10.47ms | 14.32ms | ±3.39% |      48 |

- **load small PDF (888B)** is 1.43x faster than load medium PDF (19KB)
- **load small PDF (888B)** is 21.04x faster than load form PDF (116KB)
- **load small PDF (888B)** is 221.24x faster than load heavy PDF (2.0MB)

## Saving

| Benchmark                          | ops/sec |    Mean |     p99 |    RME | Samples |
| :--------------------------------- | ------: | ------: | ------: | -----: | ------: |
| save unmodified (19KB)             |   13.3K |    75us |   164us | ±3.53% |   6,652 |
| incremental save (19KB)            |    2.2K |   447us |  3.67ms | ±6.71% |   1,120 |
| save with modifications (19KB)     |    1.2K |   867us |  2.04ms | ±2.70% |     577 |
| save heavy PDF (2.0MB)             |    95.0 | 10.53ms | 13.20ms | ±2.12% |      48 |
| incremental save heavy PDF (2.0MB) |    80.4 | 12.44ms | 18.59ms | ±3.66% |      41 |

- **save unmodified (19KB)** is 5.94x faster than incremental save (19KB)
- **save unmodified (19KB)** is 11.54x faster than save with modifications (19KB)
- **save unmodified (19KB)** is 140.05x faster than save heavy PDF (2.0MB)
- **save unmodified (19KB)** is 165.52x faster than incremental save heavy PDF (2.0MB)

## Splitting

### Extract single page

| Benchmark                                | ops/sec |    Mean |     p99 |    RME | Samples |
| :--------------------------------------- | ------: | ------: | ------: | -----: | ------: |
| extractPages (1 page from small PDF)     |    1.3K |   800us |  1.82ms | ±2.28% |     626 |
| extractPages (1 page from 100-page PDF)  |   317.2 |  3.15ms |  6.55ms | ±3.66% |     159 |
| extractPages (1 page from 2000-page PDF) |    17.5 | 57.06ms | 68.91ms | ±5.70% |      10 |

- **extractPages (1 page from small PDF)** is 3.94x faster than extractPages (1 page from 100-page PDF)
- **extractPages (1 page from small PDF)** is 71.35x faster than extractPages (1 page from 2000-page PDF)

### Split into single-page PDFs

| Benchmark                   | ops/sec |    Mean |     p99 |    RME | Samples |
| :-------------------------- | ------: | ------: | ------: | -----: | ------: |
| split 100-page PDF (0.1MB)  |    14.3 | 70.15ms | 77.05ms | ±5.11% |       8 |
| split 2000-page PDF (0.9MB) |   0.805 |   1.24s |   1.24s | ±0.00% |       1 |

- **split 100-page PDF (0.1MB)** is 17.70x faster than split 2000-page PDF (0.9MB)

### Batch page extraction

| Benchmark                                              | ops/sec |     Mean |      p99 |    RME | Samples |
| :----------------------------------------------------- | ------: | -------: | -------: | -----: | ------: |
| extract first 10 pages from 2000-page PDF              |    16.5 |  60.54ms |  64.34ms | ±3.25% |       9 |
| extract first 100 pages from 2000-page PDF             |    11.3 |  88.47ms |  90.73ms | ±1.71% |       6 |
| extract every 10th page from 2000-page PDF (200 pages) |     9.5 | 105.22ms | 111.84ms | ±5.99% |       5 |

- **extract first 10 pages from 2000-page PDF** is 1.46x faster than extract first 100 pages from 2000-page PDF
- **extract first 10 pages from 2000-page PDF** is 1.74x faster than extract every 10th page from 2000-page PDF (200 pages)

---

_Results are machine-dependent. Use for relative comparison only._

# Benchmark Report

> Generated on 2026-12-07 at 18:35:24 UTC
>
> System: linux | AMD EPYC 7763 64-Core Processor (4 cores) | 16GB RAM | Bun 1.4.5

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
| libpdf    |    63.7 |  15.71ms |  20.89ms | ±3.56% |      32 |
| pdf-lib   |     4.6 | 217.94ms | 221.96ms | ±0.98% |      10 |

- **libpdf** is 13.87x faster than pdf-lib

### Create blank PDF

| Benchmark | ops/sec |  Mean |    p99 |    RME | Samples |
| :-------- | ------: | ----: | -----: | -----: | ------: |
| libpdf    |   10.2K |  98us |  271us | ±4.54% |   5,100 |
| pdf-lib   |    2.7K | 371us | 1.83ms | ±5.34% |   1,349 |

- **libpdf** is 3.79x faster than pdf-lib

### Add 10 pages

| Benchmark | ops/sec |  Mean |    p99 |    RME | Samples |
| :-------- | ------: | ----: | -----: | -----: | ------: |
| libpdf    |    5.8K | 171us |  478us | ±1.42% |   2,921 |
| pdf-lib   |    2.0K | 498us | 2.07ms | ±4.97% |   1,005 |

- **libpdf** is 2.91x faster than pdf-lib

### Draw 50 rectangles

| Benchmark | ops/sec |   Mean |     p99 |     RME | Samples |
| :-------- | ------: | -----: | ------: | ------: | ------: |
| pdf-lib   |   733.5 | 1.36ms |  6.05ms |  ±5.44% |     367 |
| libpdf    |   132.4 | 7.55ms | 17.48ms | ±13.30% |      68 |

- **pdf-lib** is 5.54x faster than libpdf

### Load and save PDF

| Benchmark | ops/sec |     Mean |      p99 |    RME | Samples |
| :-------- | ------: | -------: | -------: | -----: | ------: |
| libpdf    |    65.1 |  15.37ms |  20.29ms | ±3.42% |      33 |
| pdf-lib   |     3.0 | 337.96ms | 369.91ms | ±4.27% |      10 |

- **libpdf** is 21.99x faster than pdf-lib

### Load, modify, and save PDF

| Benchmark | ops/sec |     Mean |      p99 |    RME | Samples |
| :-------- | ------: | -------: | -------: | -----: | ------: |
| libpdf    |    26.8 |  37.36ms |  43.98ms | ±4.29% |      14 |
| pdf-lib   |     3.1 | 321.94ms | 339.64ms | ±2.02% |      10 |

- **libpdf** is 8.62x faster than pdf-lib

### Extract single page from 100-page PDF

| Benchmark | ops/sec |   Mean |     p99 |    RME | Samples |
| :-------- | ------: | -----: | ------: | -----: | ------: |
| libpdf    |   177.7 | 5.63ms | 10.87ms | ±3.75% |      90 |
| pdf-lib   |   110.6 | 9.04ms | 13.13ms | ±3.28% |      56 |

- **libpdf** is 1.61x faster than pdf-lib

### Split 100-page PDF into single-page PDFs

| Benchmark | ops/sec |    Mean |      p99 |     RME | Samples |
| :-------- | ------: | ------: | -------: | ------: | ------: |
| pdf-lib   |    12.9 | 77.58ms |  96.68ms | ±15.01% |       7 |
| libpdf    |    10.9 | 91.80ms | 100.76ms |  ±8.43% |       6 |

- **pdf-lib** is 1.18x faster than libpdf

### Split 2000-page PDF into single-page PDFs (0.9MB)

| Benchmark | ops/sec |  Mean |   p99 |    RME | Samples |
| :-------- | ------: | ----: | ----: | -----: | ------: |
| pdf-lib   |   0.695 | 1.44s | 1.44s | ±0.00% |       1 |
| libpdf    |   0.613 | 1.63s | 1.63s | ±0.00% |       1 |

- **pdf-lib** is 1.13x faster than libpdf

### Copy 10 pages between documents

| Benchmark | ops/sec |    Mean |     p99 |    RME | Samples |
| :-------- | ------: | ------: | ------: | -----: | ------: |
| libpdf    |    98.4 | 10.16ms | 19.59ms | ±9.93% |      50 |
| pdf-lib   |    85.5 | 11.69ms | 16.57ms | ±3.43% |      43 |

- **libpdf** is 1.15x faster than pdf-lib

### Merge 2 x 100-page PDFs

| Benchmark | ops/sec |    Mean |     p99 |    RME | Samples |
| :-------- | ------: | ------: | ------: | -----: | ------: |
| pdf-lib   |    18.2 | 54.89ms | 61.37ms | ±3.36% |      10 |
| libpdf    |    12.7 | 78.91ms | 80.78ms | ±1.23% |       7 |

- **pdf-lib** is 1.44x faster than libpdf

## Copying

### Copy pages between documents

| Benchmark                       | ops/sec |    Mean |     p99 |    RME | Samples |
| :------------------------------ | ------: | ------: | ------: | -----: | ------: |
| copy 1 page                     |   764.6 |  1.31ms |  2.53ms | ±2.60% |     383 |
| copy 10 pages from 100-page PDF |   104.7 |  9.55ms | 15.46ms | ±7.10% |      53 |
| copy all 100 pages              |    23.2 | 43.03ms | 49.95ms | ±4.58% |      12 |

- **copy 1 page** is 7.30x faster than copy 10 pages from 100-page PDF
- **copy 1 page** is 32.90x faster than copy all 100 pages

### Duplicate pages within same document

| Benchmark                                 | ops/sec |   Mean |    p99 |    RME | Samples |
| :---------------------------------------- | ------: | -----: | -----: | -----: | ------: |
| duplicate page 0                          |   830.5 | 1.20ms | 2.84ms | ±2.22% |     416 |
| duplicate all pages (double the document) |   823.9 | 1.21ms | 2.46ms | ±2.16% |     412 |

- **duplicate page 0** is 1.01x faster than duplicate all pages (double the document)

### Merge PDFs

| Benchmark               | ops/sec |    Mean |     p99 |    RME | Samples |
| :---------------------- | ------: | ------: | ------: | -----: | ------: |
| merge 2 small PDFs      |   519.7 |  1.92ms |  4.17ms | ±2.85% |     260 |
| merge 10 small PDFs     |    99.5 | 10.05ms | 12.20ms | ±2.54% |      50 |
| merge 2 x 100-page PDFs |    12.3 | 81.10ms | 89.66ms | ±6.87% |       7 |

- **merge 2 small PDFs** is 5.22x faster than merge 10 small PDFs
- **merge 2 small PDFs** is 42.14x faster than merge 2 x 100-page PDFs

## Drawing

| Benchmark                           | ops/sec |    Mean |     p99 |     RME | Samples |
| :---------------------------------- | ------: | ------: | ------: | ------: | ------: |
| draw 100 lines                      |    97.9 | 10.21ms | 17.03ms |  ±9.89% |      50 |
| draw 100 rectangles                 |    75.1 | 13.31ms | 28.85ms | ±12.09% |      38 |
| draw 100 text lines (standard font) |    70.6 | 14.16ms | 20.26ms | ±10.40% |      36 |
| draw 100 circles                    |    67.4 | 14.84ms | 21.66ms |  ±8.78% |      34 |
| create 10 pages with mixed content  |    52.2 | 19.16ms | 25.85ms |  ±7.85% |      27 |

- **draw 100 lines** is 1.30x faster than draw 100 rectangles
- **draw 100 lines** is 1.39x faster than draw 100 text lines (standard font)
- **draw 100 lines** is 1.45x faster than draw 100 circles
- **draw 100 lines** is 1.88x faster than create 10 pages with mixed content

## Forms

| Benchmark         | ops/sec |    Mean |     p99 |    RME | Samples |
| :---------------- | ------: | ------: | ------: | -----: | ------: |
| read field values |   274.2 |  3.65ms |  7.11ms | ±3.17% |     138 |
| get form fields   |   251.3 |  3.98ms |  6.58ms | ±3.73% |     126 |
| flatten form      |    74.2 | 13.47ms | 20.17ms | ±4.70% |      38 |
| fill text fields  |    51.9 | 19.28ms | 31.78ms | ±8.66% |      27 |

- **read field values** is 1.09x faster than get form fields
- **read field values** is 3.69x faster than flatten form
- **read field values** is 5.29x faster than fill text fields

## Loading

| Benchmark              | ops/sec |    Mean |     p99 |    RME | Samples |
| :--------------------- | ------: | ------: | ------: | -----: | ------: |
| load small PDF (888B)  |   12.3K |    81us |   198us | ±3.40% |   6,156 |
| load medium PDF (19KB) |    8.8K |   114us |   238us | ±1.21% |   4,403 |
| load form PDF (116KB)  |   664.9 |  1.50ms |  2.82ms | ±1.96% |     333 |
| load heavy PDF (2.0MB) |    66.1 | 15.13ms | 17.61ms | ±1.90% |      34 |

- **load small PDF (888B)** is 1.40x faster than load medium PDF (19KB)
- **load small PDF (888B)** is 18.52x faster than load form PDF (116KB)
- **load small PDF (888B)** is 186.24x faster than load heavy PDF (2.0MB)

## Saving

| Benchmark                          | ops/sec |    Mean |     p99 |    RME | Samples |
| :--------------------------------- | ------: | ------: | ------: | -----: | ------: |
| save unmodified (19KB)             |    7.8K |   128us |   282us | ±3.31% |   3,898 |
| incremental save (19KB)            |    1.8K |   567us |  3.78ms | ±5.98% |     882 |
| save with modifications (19KB)     |   793.3 |  1.26ms |  2.94ms | ±2.66% |     397 |
| save heavy PDF (2.0MB)             |    65.2 | 15.35ms | 18.40ms | ±2.43% |      33 |
| incremental save heavy PDF (2.0MB) |    59.5 | 16.82ms | 22.19ms | ±2.85% |      30 |

- **save unmodified (19KB)** is 4.42x faster than incremental save (19KB)
- **save unmodified (19KB)** is 9.83x faster than save with modifications (19KB)
- **save unmodified (19KB)** is 119.65x faster than save heavy PDF (2.0MB)
- **save unmodified (19KB)** is 131.10x faster than incremental save heavy PDF (2.0MB)

## Splitting

### Extract single page

| Benchmark                                | ops/sec |    Mean |     p99 |    RME | Samples |
| :--------------------------------------- | ------: | ------: | ------: | -----: | ------: |
| extractPages (1 page from small PDF)     |   754.5 |  1.33ms |  2.66ms | ±2.83% |     378 |
| extractPages (1 page from 100-page PDF)  |   209.8 |  4.77ms |  8.29ms | ±3.83% |     105 |
| extractPages (1 page from 2000-page PDF) |    12.7 | 79.04ms | 81.86ms | ±1.62% |      10 |

- **extractPages (1 page from small PDF)** is 3.60x faster than extractPages (1 page from 100-page PDF)
- **extractPages (1 page from small PDF)** is 59.64x faster than extractPages (1 page from 2000-page PDF)

### Split into single-page PDFs

| Benchmark                   | ops/sec |    Mean |      p99 |     RME | Samples |
| :-------------------------- | ------: | ------: | -------: | ------: | ------: |
| split 100-page PDF (0.1MB)  |    10.6 | 94.38ms | 109.82ms | ±11.70% |       6 |
| split 2000-page PDF (0.9MB) |   0.651 |   1.54s |    1.54s |  ±0.00% |       1 |

- **split 100-page PDF (0.1MB)** is 16.28x faster than split 2000-page PDF (0.9MB)

### Batch page extraction

| Benchmark                                              | ops/sec |     Mean |      p99 |    RME | Samples |
| :----------------------------------------------------- | ------: | -------: | -------: | -----: | ------: |
| extract first 10 pages from 2000-page PDF              |    11.9 |  83.73ms |  89.66ms | ±5.94% |       6 |
| extract first 100 pages from 2000-page PDF             |     9.0 | 110.87ms | 113.91ms | ±2.77% |       5 |
| extract every 10th page from 2000-page PDF (200 pages) |     7.8 | 128.95ms | 137.01ms | ±8.90% |       4 |

- **extract first 10 pages from 2000-page PDF** is 1.32x faster than extract first 100 pages from 2000-page PDF
- **extract first 10 pages from 2000-page PDF** is 1.54x faster than extract every 10th page from 2000-page PDF (200 pages)

---

_Results are machine-dependent. Use for relative comparison only._

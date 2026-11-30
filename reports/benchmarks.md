# Benchmark Report

> Generated on 2026-11-30 at 18:29:51 UTC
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
| libpdf    |    61.7 |  16.22ms |  19.86ms | ±2.73% |      31 |
| pdf-lib   |     4.6 | 218.94ms | 227.03ms | ±1.57% |      10 |

- **libpdf** is 13.50x faster than pdf-lib

### Create blank PDF

| Benchmark | ops/sec |  Mean |    p99 |    RME | Samples |
| :-------- | ------: | ----: | -----: | -----: | ------: |
| libpdf    |   10.4K |  96us |  245us | ±4.59% |   5,217 |
| pdf-lib   |    2.5K | 403us | 2.00ms | ±6.18% |   1,241 |

- **libpdf** is 4.20x faster than pdf-lib

### Add 10 pages

| Benchmark | ops/sec |  Mean |    p99 |    RME | Samples |
| :-------- | ------: | ----: | -----: | -----: | ------: |
| libpdf    |    5.9K | 169us |  444us | ±1.75% |   2,965 |
| pdf-lib   |    2.0K | 496us | 2.04ms | ±4.70% |   1,008 |

- **libpdf** is 2.94x faster than pdf-lib

### Draw 50 rectangles

| Benchmark | ops/sec |   Mean |     p99 |     RME | Samples |
| :-------- | ------: | -----: | ------: | ------: | ------: |
| pdf-lib   |   783.9 | 1.28ms |  4.81ms |  ±4.84% |     392 |
| libpdf    |   140.1 | 7.14ms | 16.55ms | ±13.34% |      71 |

- **pdf-lib** is 5.59x faster than libpdf

### Load and save PDF

| Benchmark | ops/sec |     Mean |      p99 |    RME | Samples |
| :-------- | ------: | -------: | -------: | -----: | ------: |
| libpdf    |    63.9 |  15.64ms |  23.18ms | ±3.52% |      32 |
| pdf-lib   |     3.0 | 328.23ms | 352.36ms | ±3.09% |      10 |

- **libpdf** is 20.98x faster than pdf-lib

### Load, modify, and save PDF

| Benchmark | ops/sec |     Mean |      p99 |    RME | Samples |
| :-------- | ------: | -------: | -------: | -----: | ------: |
| libpdf    |    27.4 |  36.52ms |  47.27ms | ±6.97% |      14 |
| pdf-lib   |     3.2 | 313.40ms | 321.14ms | ±0.95% |      10 |

- **libpdf** is 8.58x faster than pdf-lib

### Extract single page from 100-page PDF

| Benchmark | ops/sec |   Mean |     p99 |    RME | Samples |
| :-------- | ------: | -----: | ------: | -----: | ------: |
| libpdf    |   187.6 | 5.33ms | 17.74ms | ±5.67% |      94 |
| pdf-lib   |   116.3 | 8.60ms | 13.08ms | ±3.28% |      59 |

- **libpdf** is 1.61x faster than pdf-lib

### Split 100-page PDF into single-page PDFs

| Benchmark | ops/sec |    Mean |     p99 |     RME | Samples |
| :-------- | ------: | ------: | ------: | ------: | ------: |
| pdf-lib   |    13.4 | 74.38ms | 91.78ms | ±14.98% |       7 |
| libpdf    |    11.3 | 88.40ms | 97.19ms |  ±6.57% |       6 |

- **pdf-lib** is 1.19x faster than libpdf

### Split 2000-page PDF into single-page PDFs (0.9MB)

| Benchmark | ops/sec |  Mean |   p99 |    RME | Samples |
| :-------- | ------: | ----: | ----: | -----: | ------: |
| pdf-lib   |   0.709 | 1.41s | 1.41s | ±0.00% |       1 |
| libpdf    |   0.635 | 1.58s | 1.58s | ±0.00% |       1 |

- **pdf-lib** is 1.12x faster than libpdf

### Copy 10 pages between documents

| Benchmark | ops/sec |    Mean |     p99 |    RME | Samples |
| :-------- | ------: | ------: | ------: | -----: | ------: |
| libpdf    |   105.9 |  9.44ms | 17.61ms | ±9.13% |      54 |
| pdf-lib   |    84.8 | 11.80ms | 16.93ms | ±3.46% |      43 |

- **libpdf** is 1.25x faster than pdf-lib

### Merge 2 x 100-page PDFs

| Benchmark | ops/sec |    Mean |     p99 |    RME | Samples |
| :-------- | ------: | ------: | ------: | -----: | ------: |
| pdf-lib   |    18.8 | 53.11ms | 58.52ms | ±2.67% |      10 |
| libpdf    |    12.6 | 79.37ms | 82.28ms | ±1.82% |       7 |

- **pdf-lib** is 1.49x faster than libpdf

## Copying

### Copy pages between documents

| Benchmark                       | ops/sec |    Mean |     p99 |    RME | Samples |
| :------------------------------ | ------: | ------: | ------: | -----: | ------: |
| copy 1 page                     |   729.8 |  1.37ms |  2.91ms | ±3.33% |     365 |
| copy 10 pages from 100-page PDF |   109.0 |  9.18ms | 15.95ms | ±7.42% |      55 |
| copy all 100 pages              |    23.3 | 42.98ms | 50.37ms | ±5.21% |      12 |

- **copy 1 page** is 6.70x faster than copy 10 pages from 100-page PDF
- **copy 1 page** is 31.37x faster than copy all 100 pages

### Duplicate pages within same document

| Benchmark                                 | ops/sec |   Mean |    p99 |    RME | Samples |
| :---------------------------------------- | ------: | -----: | -----: | -----: | ------: |
| duplicate page 0                          |   819.9 | 1.22ms | 3.00ms | ±2.48% |     410 |
| duplicate all pages (double the document) |   819.6 | 1.22ms | 3.08ms | ±2.56% |     410 |

- **duplicate page 0** is 1.00x faster than duplicate all pages (double the document)

### Merge PDFs

| Benchmark               | ops/sec |    Mean |     p99 |    RME | Samples |
| :---------------------- | ------: | ------: | ------: | -----: | ------: |
| merge 2 small PDFs      |   495.1 |  2.02ms |  4.05ms | ±3.73% |     248 |
| merge 10 small PDFs     |    87.4 | 11.45ms | 23.07ms | ±8.24% |      44 |
| merge 2 x 100-page PDFs |    12.7 | 78.51ms | 87.22ms | ±7.16% |       7 |

- **merge 2 small PDFs** is 5.67x faster than merge 10 small PDFs
- **merge 2 small PDFs** is 38.87x faster than merge 2 x 100-page PDFs

## Drawing

| Benchmark                           | ops/sec |    Mean |     p99 |     RME | Samples |
| :---------------------------------- | ------: | ------: | ------: | ------: | ------: |
| draw 100 lines                      |   103.5 |  9.66ms | 15.24ms | ±10.00% |      52 |
| draw 100 rectangles                 |    76.2 | 13.12ms | 26.97ms | ±11.44% |      39 |
| draw 100 text lines (standard font) |    73.8 | 13.54ms | 18.73ms |  ±9.34% |      37 |
| draw 100 circles                    |    69.4 | 14.42ms | 21.73ms |  ±8.72% |      35 |
| create 10 pages with mixed content  |    53.9 | 18.56ms | 23.41ms |  ±7.93% |      27 |

- **draw 100 lines** is 1.36x faster than draw 100 rectangles
- **draw 100 lines** is 1.40x faster than draw 100 text lines (standard font)
- **draw 100 lines** is 1.49x faster than draw 100 circles
- **draw 100 lines** is 1.92x faster than create 10 pages with mixed content

## Forms

| Benchmark         | ops/sec |    Mean |     p99 |    RME | Samples |
| :---------------- | ------: | ------: | ------: | -----: | ------: |
| read field values |   274.8 |  3.64ms |  7.59ms | ±3.80% |     138 |
| get form fields   |   256.7 |  3.90ms |  6.06ms | ±3.25% |     129 |
| flatten form      |    79.3 | 12.61ms | 22.26ms | ±6.20% |      40 |
| fill text fields  |    53.6 | 18.66ms | 26.83ms | ±7.95% |      27 |

- **read field values** is 1.07x faster than get form fields
- **read field values** is 3.47x faster than flatten form
- **read field values** is 5.13x faster than fill text fields

## Loading

| Benchmark              | ops/sec |    Mean |     p99 |    RME | Samples |
| :--------------------- | ------: | ------: | ------: | -----: | ------: |
| load small PDF (888B)  |   12.5K |    80us |   185us | ±3.46% |   6,235 |
| load medium PDF (19KB) |    9.0K |   111us |   244us | ±1.16% |   4,492 |
| load form PDF (116KB)  |   728.0 |  1.37ms |  2.62ms | ±2.00% |     364 |
| load heavy PDF (2.0MB) |    60.6 | 16.49ms | 19.32ms | ±2.04% |      31 |

- **load small PDF (888B)** is 1.39x faster than load medium PDF (19KB)
- **load small PDF (888B)** is 17.13x faster than load form PDF (116KB)
- **load small PDF (888B)** is 205.69x faster than load heavy PDF (2.0MB)

## Saving

| Benchmark                          | ops/sec |    Mean |     p99 |    RME | Samples |
| :--------------------------------- | ------: | ------: | ------: | -----: | ------: |
| save unmodified (19KB)             |    7.7K |   130us |   326us | ±3.17% |   3,853 |
| incremental save (19KB)            |    1.8K |   570us |  3.53ms | ±5.69% |     877 |
| save with modifications (19KB)     |   783.7 |  1.28ms |  2.99ms | ±2.69% |     392 |
| save heavy PDF (2.0MB)             |    64.2 | 15.56ms | 18.17ms | ±2.07% |      33 |
| incremental save heavy PDF (2.0MB) |    59.0 | 16.95ms | 27.56ms | ±5.13% |      30 |

- **save unmodified (19KB)** is 4.39x faster than incremental save (19KB)
- **save unmodified (19KB)** is 9.83x faster than save with modifications (19KB)
- **save unmodified (19KB)** is 119.94x faster than save heavy PDF (2.0MB)
- **save unmodified (19KB)** is 130.63x faster than incremental save heavy PDF (2.0MB)

## Splitting

### Extract single page

| Benchmark                                | ops/sec |    Mean |     p99 |    RME | Samples |
| :--------------------------------------- | ------: | ------: | ------: | -----: | ------: |
| extractPages (1 page from small PDF)     |   790.6 |  1.26ms |  2.51ms | ±2.47% |     396 |
| extractPages (1 page from 100-page PDF)  |   210.4 |  4.75ms |  9.85ms | ±4.10% |     106 |
| extractPages (1 page from 2000-page PDF) |    12.6 | 79.60ms | 85.73ms | ±2.98% |      10 |

- **extractPages (1 page from small PDF)** is 3.76x faster than extractPages (1 page from 100-page PDF)
- **extractPages (1 page from small PDF)** is 62.93x faster than extractPages (1 page from 2000-page PDF)

### Split into single-page PDFs

| Benchmark                   | ops/sec |    Mean |     p99 |    RME | Samples |
| :-------------------------- | ------: | ------: | ------: | -----: | ------: |
| split 100-page PDF (0.1MB)  |    11.3 | 88.53ms | 96.17ms | ±6.00% |       6 |
| split 2000-page PDF (0.9MB) |   0.663 |   1.51s |   1.51s | ±0.00% |       1 |

- **split 100-page PDF (0.1MB)** is 17.04x faster than split 2000-page PDF (0.9MB)

### Batch page extraction

| Benchmark                                              | ops/sec |     Mean |      p99 |    RME | Samples |
| :----------------------------------------------------- | ------: | -------: | -------: | -----: | ------: |
| extract first 10 pages from 2000-page PDF              |    12.3 |  81.59ms |  84.81ms | ±2.73% |       7 |
| extract first 100 pages from 2000-page PDF             |     8.4 | 118.91ms | 132.38ms | ±8.21% |       5 |
| extract every 10th page from 2000-page PDF (200 pages) |     7.6 | 131.94ms | 141.17ms | ±7.61% |       4 |

- **extract first 10 pages from 2000-page PDF** is 1.46x faster than extract first 100 pages from 2000-page PDF
- **extract first 10 pages from 2000-page PDF** is 1.62x faster than extract every 10th page from 2000-page PDF (200 pages)

---

_Results are machine-dependent. Use for relative comparison only._

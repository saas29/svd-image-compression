# SVD Image Compression

![Python](https://img.shields.io/badge/python-3.9%2B-blue)
![NumPy](https://img.shields.io/badge/NumPy-linear%20algebra-013243)
![License](https://img.shields.io/badge/license-MIT-green)

A hands-on notebook that explains **Singular Value Decomposition (SVD)** from first principles and then uses it for **lossy image compression**, using only NumPy and Matplotlib.

## What you will learn

- What `A = U Σ Vᵀ` means and what each factor represents.
- How to compute an SVD with `np.linalg.svd` and rebuild the matrix exactly.
- How singular values relate to the eigenvalues of `AAᵀ` and `AᵀA`.
- How to compress a grayscale image by keeping only the top-*k* singular values.
- How to measure the storage saved by a rank-*k* approximation.

## Notebook outline

| Part | Content |
|---|---|
| 1. Theory | The decomposition `A = U Σ Vᵀ` explained in plain language |
| 2. Worked example | SVD of a small 3 x 2 matrix, exact reconstruction, and the check `d == sqrt(eigenvalues of AᵀA)` |
| 3. Practical application | Load an image, convert it to grayscale, take its SVD |
| 4. Low-rank reconstruction | Rebuild with n = 1, 2, 4, 8, 16, 32 and 64 components |
| 5. Compression ratio | Storage cost of the rank-64 approximation |

## Result

For a 600 x 900 image, the rank-64 approximation stores:

```
64*600 + 64*64 + 64*900 = 100,096 values   vs.   600*900 = 540,000 values
```

That is about **18.5% of the original size**, and the main structure of the image is still clearly visible.

In general, a rank-*k* approximation of an `m x n` image stores `k(m + n + 1)` numbers instead of `m*n`, so the saving grows as *k* gets smaller relative to the image size.

## Getting started

```bash
git clone https://github.com/saas29/svd-image-compression.git
cd svd-image-compression
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook SVD_image_compression.ipynb
```

> **Note:** the notebook opens an image named `svd mri.jpg` in the project folder. Put any image there under that name, or change the filename in the `Image.open(...)` cell. Update `full_representation` and `svd64_rep` to match your image's height and width.

## Repository structure

```
.
├── SVD_image_compression.ipynb   # theory, worked example, image compression
├── requirements.txt
├── LICENSE
└── README.md
```

## Possible extensions

- Plot the singular value spectrum and pick *k* from the energy it retains.
- Compute reconstruction error (RMSE or PSNR) for each *k*.
- Compress colour images by applying SVD to each RGB channel.
- Compare against JPEG compression at a similar file size.

## License

Released under the [MIT License](LICENSE).

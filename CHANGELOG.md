# Changelog

## [2.2.11] - 2026-12-28

### Changed
- Bump dependencies to latest: fastapi 0.168.3 -> 0.168.4, onnx 1.23.2 -> 1.24.0, protobuf 7.37.0 -> 7.37.1, python-multipart 0.0.36 -> 0.0.37, filelock 4.6.2 -> 4.7.0, starlette 1.10.0 -> 1.11.2, imageio 2.38.2 -> 2.39.0, markdown 3.11.4 -> 3.11.5, pygments 2.21.0 -> 2.21.1, cuda-pathfinder 1.10.0 -> 1.10.2
- Bump CUDA from 13.2.1 to 13.4.3 and PyTorch CUDA wheel from 2.16.0+cu132 to 2.16.0+cu134
- Adopt GitHub Actions workflow dependency lockfiles (`.github/workflows/actions.lock`), pin actions to full semver tags, and add a `verify-lockfile` workflow (`github/gh-actions-lock@verify/v0.5.1`)

## [2.2.10] - 2026-12-21

### Changed
- Bump dependencies to latest: fastapi 0.168.1 -> 0.168.3, uvicorn 0.57.0 -> 0.58.0, torch 2.15.0 -> 2.16.0, tqdm 4.70.1 -> 4.70.2, python-multipart 0.0.34 -> 0.0.36, filelock 4.6.1 -> 4.6.2, markdown-it-py 4.3.0 -> 4.4.0, opentelemetry-api 1.46.1 -> 1.46.2, platformdirs 4.15.1 -> 4.16.0
- Bump NVIDIA CUDA runtime wheels (cublas 13.4.1.3 -> 13.4.3.11, cudnn 9.26.0.51 -> 9.28.1.4, cusparselt 0.8.1 -> 0.8.1.post1, nccl 2.30.7 -> 2.32.3, nvshmem 3.7.2 -> 3.8.0)
- Bump synced PyTorch CUDA wheels from 2.15.0+cu132 to 2.16.0+cu132
- Bump uv from 0.13.15 to 0.14.0

## [2.2.9] - 2026-12-18

### Changed
- Migrate dependency management from pip and `requirements.txt` to uv with `pyproject.toml` and `uv.lock`
- Enforce a 3-day minimum dependency age with `exclude-newer = "3 days"` and Dependabot cooldown
- Roll back dependencies newer than 3 days: fastapi 0.168.3 -> 0.168.1, uvicorn 0.58.0 -> 0.57.0, torch 2.16.0 -> 2.15.0, tqdm 4.70.2 -> 4.70.1, python-multipart 0.0.36 -> 0.0.34
- Resolve PyTorch CUDA 13.2 wheels from `uv.lock` and remove `TORCH_VERSION`/`INDEX_URL` Docker build args

## [2.2.8] - 2026-12-18

### Changed
- Bump dependencies to latest: fastapi 0.168.0 -> 0.168.3, uvicorn 0.56.0 -> 0.58.0, PyYAML 6.0.4 -> 6.0.5, insightface 2.1 -> 2.2, python-multipart 0.0.34 -> 0.0.36, tqdm 4.70.1 -> 4.70.2, torch 2.15.0 -> 2.16.0
- Bump PyTorch CUDA wheel from 2.15.0+cu132 to 2.16.0+cu132

## [2.2.7] - 2026-12-17

### Changed
- Port FaceFusion 3.10.0 `alphaface_256` weight fix: target embedding is no longer L2-normalized during identity blending
- Require Python 3.12 or newer at startup (matching FaceFusion 3.10.0)
- Pin `onnxruntime-gpu>=1.32.0` in Dockerfile (matching FaceFusion 3.10.0)

## [2.2.6] - 2026-12-14

### Changed
- Bump dependencies to latest: fastapi 0.165.2 -> 0.168.0, uvicorn 0.55.0 -> 0.56.0, protobuf 7.36.2 -> 7.37.0

## [2.2.5] - 2026-12-07

### Changed
- Bump dependencies to latest: fastapi 0.165.0 -> 0.165.2

## [2.2.4] - 2026-11-30

### Changed
- Bump dependencies to latest: uvicorn 0.54.0 -> 0.55.0, httpx 0.28.1 -> 0.29.0

## [2.2.3] - 2026-11-23

### Changed
- Bump dependencies to latest: fastapi 0.163.1 -> 0.165.0, pydantic 2.14.3 -> 2.14.4, PyYAML 6.0.3 -> 6.0.4, opencv-python 5.0.0.93 -> 5.1.0.95, python-multipart 0.0.33 -> 0.0.34

## [2.2.2] - 2026-11-16

### Changed
- Bump dependencies to latest: fastapi 0.162.2 -> 0.163.1, numpy 2.5.4 -> 2.5.5, onnxruntime 1.31.1 -> 1.32.0, pytest-asyncio 1.4.1.post1 -> 1.5.0

## [2.2.1] - 2026-11-09

### Changed
- Bump dependencies to latest: fastapi 0.162.0 -> 0.162.2, pydantic 2.14.2 -> 2.14.3

## [2.2.0] - 2026-11-02

### Changed
- Bump dependencies to latest: pydantic 2.14.1 -> 2.14.2, onnxruntime 1.31.0 -> 1.31.1, torch 2.14.1 -> 2.15.0, torchvision 0.29.1 -> 0.29.2, python-multipart 0.0.32 -> 0.0.33, pytest 9.1.1 -> 9.2.0, pytest-asyncio 1.4.1 -> 1.4.1.post1
- Bump CUDA from 13.0.3 to 13.2.1 and PyTorch CUDA wheel from 2.14.1+cu130 to 2.15.0+cu132

## [2.1.8] - 2026-10-26

### Changed
- Bump dependencies to latest: fastapi 0.146.0 -> 0.162.0, pytest-asyncio 1.4.0 -> 1.4.1

## [2.1.7] - 2026-10-19

### Changed
- Bump dependencies to latest: fastapi 0.143.0 -> 0.146.0, Pillow 12.3.0 -> 13.0.0, pytest-mock 3.16.0 -> 3.17.0

## [2.1.6] - 2026-10-13

### Changed
- Bump dependencies to latest: fastapi 0.142.2 -> 0.143.0, pydantic 2.13.5 -> 2.14.1, numpy 2.5.3 -> 2.5.4, onnx 1.23.1 -> 1.23.2, onnxruntime 1.30.0 -> 1.31.0

## [2.1.5] - 2026-10-05

### Changed
- Bump dependencies to latest: fastapi 0.141.1 -> 0.142.2, insightface 2.0 -> 2.1, lmdb 2.3.0 -> 3.0.0, onnx 1.23.0 -> 1.23.1, torch 2.14.0 -> 2.14.1, torchvision 0.29.0 -> 0.29.1, python-dotenv 1.2.3 -> 1.2.4, pytest-mock 3.15.1 -> 3.16.0
- Bump PyTorch CUDA wheel from 2.14.0+cu130 to 2.14.1+cu130

## [2.1.4] - 2026-09-28

### Changed
- Bump uvicorn requirement from >=0.53.0 to >=0.54.0
- Bump onnx from 1.22.0 to 1.23.0

## [2.1.3] - 2026-09-21

### Changed
- Bump protobuf requirement from >=7.36.1 to >=7.36.2

## [2.1.2] - 2026-09-14

### Fixed
- Fix StarletteDeprecationWarning from fastapi.testclient/starlette.testclient with httpx: update pytest.ini filterwarnings to ignore starlette.exceptions.StarletteDeprecationWarning

## [2.1.1] - 2026-09-14

### Changed
- Bump dependencies to latest: uvicorn 0.52.4 -> 0.53.0, insightface 1.0.1 -> 2.0, onnxruntime 1.29.0 -> 1.30.0, tqdm 4.70.0 -> 4.70.1
- Verify GitHub Actions at latest major: actions/checkout v7, actions/setup-python v7, docker/setup-buildx-action v4, docker/login-action v4, actions/upload-artifact v7

## [2.1.0] - 2026-09-07

### Added
- Port `alphaface_256` from FaceFusion 3.9.0: new 256x256 face swapper (AlphaFace, Non-Commercial, 2026) with arcface_128 warp template, raw embedding (no converter), L2-normalized target blending, 256x256/512x512/768x768/1024x1024 resolutions

## [2.0.6] - 2026-09-07

### Changed
- Bump CUDA from 12.6.3 to 13.0.3 (ubuntu22.04 -> ubuntu24.04) and PyTorch from 2.13.0+cu126 to 2.14.0+cu130
- Update Python dependencies to latest: Pillow 12.3.0, PyYAML 6.0.3, addict 2.4.0, future 1.0.0, lmdb 2.3.0, lpips 0.1.4, numpy 2.5.3, onnxruntime 1.29.0, opencv-python 5.0.0.93, protobuf 7.36.1, scikit-image 0.26.0, scipy 1.18.1, tb-nightly 2.21.0, torch 2.14.0, torchvision 0.29.0, tqdm 4.70.0, yapf 0.43.0, python-dotenv 1.2.3, python-multipart 0.0.32

## [2.0.5] - 2026-08-24

### Changed
- Bump CUDA from 12.4.1 to 12.6.3 and PyTorch from 2.6.0+cu124 to 2.13.0+cu126
- Bump uvicorn requirement from >=0.52.3 to >=0.52.4

## [2.0.4] - 2026-08-17

### Changed
- Bump fastapi requirement from >=0.140.0 to >=0.141.1
- Bump uvicorn requirement from >=0.52.0 to >=0.52.3

## [2.0.3] - 2026-07-27

### Changed
- Bump fastapi requirement from >=0.139.2 to >=0.140.0

## [2.0.2] - 2026-07-16

### Fixed
- Fix ImportError: rename app/queue to app/job_queue to avoid shadowing Python stdlib queue module

## [2.0.1] - 2026-07-16

### Changed
- Renamed project from inswapper-flask-api to FaceSwap API (faceswap-api)
- Updated GitHub repository description and tags

### Fixed
- Fix Dockerfile: clone CodeFormer before running download_models.py to avoid directory conflict
- Fix CI: add missing pytest-asyncio to requirements.txt
- Fix CI: add asyncio_mode = auto to pytest.ini
- Fix CI: mock cv2 in restoration tests to avoid real OpenCV calls

## [2.0.0] - 2026-07-15

### Added
- Migrated from Flask to FastAPI with uvicorn, async lifespan, and auto-generated OpenAPI docs at `/docs`
- VRAM-safe async job queue (asyncio.Queue with single serial worker) — processes one request at a time to prevent GPU OOM
- 13 face swap models: inswapper, simswap, ghost, hififace, hyperswap, blendswap, uniface with per-model metadata
- docker-bake.hcl with provenance and SBOM attestations
- GitHub Actions CI workflow: test, detect changes, build and push to ghcr.io
- Dependabot configuration for pip, Docker, and GitHub Actions
- Enhanced FaceFusion-based swap pipeline: cv2.estimateAffinePartial2D + RANSAC warp, soft-edge box mask paste-back, 4 source preparation strategies, identity blending
- Face selector: 7 sort orders (left-right, right-left, top-bottom, small-large, large-small, best-worst, worst-best), gender filter (male/female), age range filter
- Configurable mask controls: per-edge padding and blur
- Configurable face swap resolution per model
- Lazy model loading with caching — only loads model on first use
- Model download script: downloads all 13 ONNX files, 3 embedding converters, insightface buffalo_l, and 4 CodeFormer weight files
- Comprehensive test suite: 203 tests, zero warnings
- `pytest.ini` and `.coveragerc` with coverage configured by default

### Changed
- License changed from GPL v3 to OpenRAIL-AS (matching FaceFusion)
- `GET /` health endpoint now returns available models and queue depth
- `POST /faceswap` returns `202 Accepted` with a job ID (async queue mode)
- `POST /faceswap/sync` blocks until complete (backward compatible mode)
- Updated Dockerfile: CUDA 12.4.1 base image, PyTorch with CUDA 12.4 wheels, onnxruntime-gpu, models pre-downloaded in build
- Enhanced CodeFormer restoration with graceful GPU error degradation and automatic upscale limiting for large images
- Reorganized into `app/` package with services/routes/models/queue separation

### Removed
- Flask and waitress dependencies
- Old `app.py` and `restoration.py` flat files (replaced by package)

### Fixed
- CodeFormer restoration error handling: gracefully falls back to original crop on GPU errors

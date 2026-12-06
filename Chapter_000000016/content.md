# Chapter 16: Image and Video Data Preparation

## Or: A Deep Dive into the Chaos of Pixels and Frames

A Fortune 500 retailer set out to build a video analytics platform to monitor store shelves and foot traffic across hundreds of locations. They had the budget, the engineering headcount, and a six-month runway. What they lacked was an understanding of what video files sitting on disk actually contain.

Six months later, the finished platform could process three hours of video per day—not three hours per machine, three hours total across their entire GPU cluster. One intern with consumer editing software on a laptop could outrun a $2 million pipeline.

The postmortem uncovered four separate data surprises sitting inside the raw camera feeds. Roughly 30 percent of the incoming files contained corrupted or truncated frames that stalled or crashed decoders silently. Another 20 percent used variable frame rates—security cameras that recorded 30 frames per second during motion and dropped to 5 frames per second when the aisle sat empty—which shattered every downstream timestamp calculation that assumed a steady 30 fps. Forty percent arrived encoded in H.265 (HEVC), which their GPU cluster could not hardware-accelerate because of licensing and driver mismatches, forcing slow CPU fallback. Only 10 percent of the footage actually matched the constant-frame-rate H.264 format the pipeline expected.

Storage blew up at the same time. The team budgeted for 100 TB based on raw camera archives, and burned past 400 TB on preprocessed frame caches alone before counting backups, resized copies, or extracted feature vectors.

Every chapter in Part V assumed your data already sat in rows and columns. Image and video files do not arrive as clean tables. They arrive wrapped in decades of compression tricks, camera quirks, color standards, and hidden metadata—and until you unpack those honestly, your vision model is learning from artifacts instead of the world in front of the lens.

---

## 16.1 The Fundamental Problem: Media Files Are Not What They Seem

When people picture an image in a machine learning tutorial, they imagine a tidy grid of colored dots: height times width times three channels (red, green, blue), each number between 0 and 255. That grid is what a neural network *consumes*. It is almost never what sits inside the file on disk.

Take a single `1920 × 1080` color photograph. Uncompressed, that grid is `1920 × 1080 × 3 = 6,220,800` bytes—roughly 6.2 MB of raw numbers. Yet a JPEG photo from a phone is often 400 KB, less than a tenth that size. Video compresses even harder: an uncompressed hour of 1080p video at 30 frames per second would eat roughly 670 GB, while a compressed MP4 of the same hour fits comfortably in 2 to 4 GB.

That compression gap—10x for photos, 100x to 300x for video—is where your preprocessing bugs hide. To shrink files that dramatically, image and video formats rely on containers (like `.mp4`, `.mov`, `.mkv`), compression algorithms (codecs), color translation tables, and metadata headers. A `.jpg` file is a small binary program of instructions telling a decoder how to approximate a grid of pixels. An `.mp4` file is a box holding compressed frame differences that depend on neighboring frames in both directions.

Getting media data ready for ML means turning messy, compressed, inconsistently tagged files into honest, uniform numeric arrays—without quietly scrambling colors, flipping people sideways, blowing up your storage bill, or leaking augmented copies across train and test splits.

---

## 16.2 Images: File Formats, Color Spaces, and EXIF Nightmares

Three image-level traps break more vision pipelines than any neural-network hyperparameter: lying file extensions, mismatched color spaces, and stripped orientation metadata.

### File format deception and magic bytes

A file ending in `.jpg` is frequently not a JPEG. Users rename `.png` screenshots to `.jpg` thinking that converts them; web crawlers save HTML 404 error pages under `.jpg` filenames; legacy back-office systems dump `.bmp` or `.pdf` files into image buckets. Production ingestion pipelines routinely find 5 to 15 percent of uploaded "JPEGs" are some other format entirely—or truncated half-downloads that fail mid-epoch three hours into training.

The reliable check is something called "magic bytes", where you read the first few raw bytes of the file itself instead of trusting the filename extension, because every standard format begins with a fixed byte signature (`FF D8` for JPEG, `89 50 4E 47` for PNG). Pair a quick header check with Pillow's `verify()` call before accepting files into a training manifest:

```python
from PIL import Image

def detect_format(path):
    with open(path, "rb") as f:
        header = f.read(12)
    if header[:2] == b"\xff\xd8":
        return "JPEG"
    if header[:8] == b"\x89PNG\r\n\x1a\n":
        return "PNG"
    if header[:4] == b"RIFF" and header[8:12] == b"WEBP":
        return "WEBP"
    return "UNKNOWN"

# Confirm the full compressed payload actually decodes without corruption
with Image.open("sample.jpg") as img:
    img.verify()
```

Note one Pillow quirk: `img.verify()` checks file integrity without decoding the entire pixel buffer, and you must reopen the file afterward to actually read pixels. Running this gate once at ingestion costs milliseconds per file and prevents mysterious dataloader crashes at 3 a.m.

### Color spaces: why RGB(255, 0, 0) is not one color

Write down `RGB(255, 0, 0)` and most engineers assume that means "pure red." It does not. It means "maximum value in channel one" inside whatever color dictionary the file uses. Think of it like writing "temperature = 30": in Celsius that is a hot summer day, in Fahrenheit it is freezing.

That dictionary is something called a "color space", where the file declares which physical colors its numeric channel values map to (for instance, sRGB for standard web monitors versus Adobe RGB for studio cameras). The exact same numbers `(255, 0, 0)` represent a noticeably deeper red in Adobe RGB than in sRGB.

An online clothing retailer hit this directly when their product-color classifier passed offline checks and then mislabeled red dresses as orange and blue shirts as purple in production. Their studio photographers shot in Adobe RGB, an image resizer stripped the embedded color profile, and the pipeline read the raw channel values as sRGB. The model had done nothing wrong—in sRGB, those raw pixel numbers literally *were* orange.

In domains where subtle color differences carry real weight—dermatology scans, traffic-light detection, crop-disease monitoring—ignoring embedded ICC color profiles silently corrupts your features. Convert every image with an embedded profile into standard sRGB at ingestion using Pillow's `ImageCms`:

```python
import io
from PIL import Image, ImageCms

def to_srgb(img):
    icc = img.info.get("icc_profile")
    if icc:
        src = ImageCms.ImageCmsProfile(io.BytesIO(icc))
        dst = ImageCms.createProfile("sRGB")
        img = ImageCms.profileToProfile(img, src, dst, outputMode="RGB")
    return img.convert("RGB")
```

Notice the final `.convert("RGB")` too: it catches grayscale (1-channel), RGBA (4-channel with transparency), and CMYK (4-channel print) images so every array entering your model has the exact three channels it expects.

### EXIF metadata and the sideways-face bug

Cameras and smartphones attach a block of structured tags to photos called "EXIF metadata" (Exchangeable Image File Format), where the device records capture details alongside the pixels—timestamp, lens settings, camera model, GPS coordinates, and sometimes an embedded thumbnail of the original uncropped photo.

EXIF creates two opposite hazards. First is privacy: phone photos often carry GPS coordinates stored to six decimal places (~11 centimeters of numeric precision, with real consumer phone GPS accuracy around 3 to 5 meters), timestamps, and device identifiers—enough to reveal where a customer lives or where a clinical photo was taken. Even if you crop a sensitive border out of a photo, an untouched EXIF thumbnail can still contain the full original image.

Second is the **Orientation tag**. Phone cameras rarely rotate the pixel grid in memory when you hold your phone vertically. Instead, they save the raw pixels sideways in landscape and set an EXIF Orientation flag from 1 to 8 (four rotations—0°, 90°, 180°, 270°—plus mirrored versions) telling viewer apps how to display it upright.

A social platform stripped all EXIF tags from uploads "for privacy" before running face detection. Desktop uploads worked fine; mobile accuracy fell off a cliff. Roughly 87 percent of mobile photos were entering the model rotated 90 degrees sideways because the pipeline threw away the orientation flag before rotating the pixels.

The fix is a strict two-step order: **apply the orientation transform to the pixels first, then strip the metadata**:

```python
from PIL import Image, ImageOps

with Image.open("phone_photo.jpg") as raw:
    upright = ImageOps.exif_transpose(raw).convert("RGB")
    # Saving without exif= drops GPS, camera serials, and old thumbnails
    upright.save("clean.jpg", quality=95)
```

One line—`ImageOps.exif_transpose`—bakes the rotation directly into the pixel array so stripping EXIF afterward leaves an upright, privacy-safe image.

---

## 16.3 Data Augmentation: Geometric, Photometric, and Advanced Methods

Suppose you are training a defect detector on 1,500 photos of circuit boards. In real life, a slightly dimmer light bulb, a camera shifted two millimeters left, or a board rotated five degrees still shows the exact same defect. A naive model trained only on those 1,500 static photos can memorize the exact pixel coordinates and room lighting of the training shots and fail the next morning when the overhead light dims.

To teach the model which changes should *not* change the label, teams use something called "data augmentation", where you generate slightly altered training copies of your existing images on the fly—flipping, cropping, rotating, or adjusting brightness—so the model learns the underlying object rather than incidental camera habits (for example, turning 1,500 circuit-board photos into tens of thousands of realistic lighting and alignment variations).

Augmentation sounds harmless until you pick a transform that changes the true label. Think through three trivial examples:

- **Cat photo**: flipping left-to-right still shows a cat. Valid augmentation.
- **Handwritten digits**: flipping a `"6"` upside down turns it into a `"9"`, and mirroring a `"b"` turns it into a `"d"`. You just manufactured mislabeled training data.
- **Chest X-rays**: flipping left-to-right puts the heart on the right side of the chest—a rare medical condition (dextrocardia) that teaches a clinical model bad anatomy.

Every augmentation is a claim about what symmetries exist in your domain:

- **Geometric transforms** move pixels: random crops, small rotations, scaling, horizontal flips. Great when object identity does not depend on exact position or left/right orientation.
- **Photometric transforms** shift color and lighting: brightness, contrast, saturation jitter, slight Gaussian blur, JPEG compression noise. Helpful when cameras, weather, or lighting vary—dangerous when exact color *is* the label (like ripeness grading or dermatology).
- **Mixing transforms** (Mixup and CutMix) blend two training images and their labels together—for instance, pasting a rectangle of a dog photo onto a cat photo and setting the target to 30% dog, 70% cat. They often smooth overconfident predictions on larger datasets, though they make no sense when fine-grained local detail (like a tiny hairline crack) defines the class.

In PyTorch, `torchvision.transforms.v2` applies augmentations cleanly during training:

```python
from torchvision.transforms import v2

train_aug = v2.Compose([
    v2.RandomResizedCrop(224, scale=(0.8, 1.0)),
    v2.RandomHorizontalFlip(p=0.5),
    v2.ColorJitter(brightness=0.2, contrast=0.2),
])
```

(The third-party `albumentations` library is the go-to alternative when you also need bounding boxes or segmentation masks transformed in lockstep with the image.)

**Never augment before splitting, and never augment your validation or test sets.** If you save ten augmented versions of each photo to disk and *then* run a random train/test split, nine near-copies of a test photo end up in your training set. Your offline accuracy shoots to 99 percent while production performance collapses—the exact same leakage pattern Chapters 13 and 15 warned about, wearing image files instead of tabular rows. Split by original image (or better yet, by original user, patient, or capture session) first, and apply random augmentations strictly inside the training dataloader.

---

## 16.4 Transfer Learning with Pre-trained Models

Suppose your company has 2,000 labeled photos of damaged shipping boxes and wants a classifier. Training a modern convolutional network or Vision Transformer from scratch on 2,000 images will overfit immediately—those architectures carry tens of millions of weights that expect millions of examples to learn basic edges, textures, and shapes.

Instead of teaching a model what an edge or a shadow is from zero, vision teams rely on something called "transfer learning", where you start from a model already trained on millions of general images (such as ImageNet or web-scale image-text pairs like CLIP) and either fine-tune its weights on your small dataset or freeze it to extract compact feature vectors (turning a 150,528-number `224 × 224 × 3` box photo into a single 512-number embedding you can hand straight to logistic regression or gradient boosting).

From a data-preparation perspective, transfer learning creates one strict obligation: **you must match the exact preprocessing contract the pretrained model was trained with.** Every mismatch silently degrades features without raising an error:

- **Channel order (the OpenCV BGR trap).** Pillow loads images in Red-Green-Blue (`RGB`) order. OpenCV's `cv2.imread` loads them in Blue-Green-Red (`BGR`) order for historical reasons. Pass a `BGR` OpenCV array straight into a pretrained `RGB` backbone and every red stop sign arrives looking blue—still valid numbers between 0 and 255, zero exceptions thrown, quietly crippled accuracy.
- **Pixel scaling and channel normalization.** Many pretrained vision models expect pixel intensities scaled from `[0, 255]` down to `[0.0, 1.0]` and then standardized per channel using ImageNet's training mean and standard deviation (`mean=[0.485, 0.456, 0.406]`, `std=[0.229, 0.224, 0.225]`). Others (like CLIP or SigLIP) use their own mean and std. Forgetting the `/ 255.0` division or using the wrong constants shifts every input hundreds of standard deviations away from what the pretrained weights expect.
- **Resize and aspect ratio.** Squashing a wide `16:9` panoramic security camera frame straight into a `224 × 224` square warps every person into a skinny stick figure. Center-cropping cuts off objects near the edges. Decide deliberately between center-crop, resize-and-pad (letterboxing), or tiling—and verify visually by saving ten preprocessed model inputs back to PNG and looking at them.

Here is the minimal OpenCV-to-tensor preprocessing pipeline that gets channel order and normalization right:

```python
import cv2
import numpy as np

bgr = cv2.imread("box.jpg")
rgb = cv2.cvtColor(bgr, cv2.COLOR_BGR2RGB)
resized = cv2.resize(rgb, (224, 224), interpolation=cv2.INTER_AREA)

# Scale to [0, 1], then standardize with ImageNet channel stats
arr = resized.astype(np.float32) / 255.0
mean = np.array([0.485, 0.456, 0.406], dtype=np.float32)
std = np.array([0.229, 0.224, 0.225], dtype=np.float32)
norm = (arr - mean) / std
```

When using model hubs like `timm` or Hugging Face `transformers`, prefer pulling the model's bundled preprocessing config directly rather than typing resize dimensions and normalization numbers from memory.

---

## 16.5 Video: The Three-Frame Monte and Codec Wars

Video looks like "just a stack of images" until you try to read frame 300 from ten thousand MP4 files and your training cluster grinds to a halt.

### I-frames, P-frames, and B-frames

Think of an old hand-drawn flipbook. Drawing the entire room background on every single page wastes ink when only a person's arm moved. Modern video compression uses the same shortcut, packing footage into three kinds of frames—something called "I-frames, P-frames, and B-frames", where only occasional anchor frames store a full picture while most frames store only the motion and pixel differences relative to neighboring frames:

- **I-frames (Intra-frames):** Complete standalone images, roughly like JPEGs. They appear every 1 to 10 seconds (called the GOP, or Group of Pictures, interval) and are the *only* frames a decoder can read on their own.
- **P-frames (Predictive frames):** Store only what changed since an earlier frame ("shift this block left four pixels, darken that corner").
- **B-frames (Bidirectional frames):** Store differences referencing *both* earlier and later frames—meaning the decoder must look ahead in the file before it can assemble the current frame.

Now watch what happens when a training script asks for "every 30th frame" by random-access seeking. To hand you frame 30, the decoder has to jump back to the nearest preceding I-frame (maybe frame 0), decode every P-frame in order up to frame 30, decode any surrounding frames needed by B-frames, and only then emit the single frame you requested. Asking for one frame just made your CPU decode 30 or more frames. Do that randomly across a million clips during training and your expensive GPUs spend 95 percent of their time waiting on video decoding.

Two practical defenses avoid that bottleneck: decode clips sequentially in chunks (or pre-extract fixed-stride frames or keyframes during an offline batch job), and inspect stream metadata *before* writing frame-counting logic.

### Variable frame rates and the codec wars

Every video file is shaped by its **codec** (short for coder-decoder—the compression standard that turns raw frames into bytes and back, such as H.264, H.265, VP9, or AV1) and its timing track.

Inspecting a video with `ffprobe` (part of the `ffmpeg` command-line toolkit) catches codec mismatches and variable frame rates in under a second:

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,width,height,r_frame_rate,avg_frame_rate \
  -of default=noprint_wrappers=1 clip.mp4
```

Compare `r_frame_rate` against `avg_frame_rate`. When those two numbers disagree sharply (say `30/1` versus `14.2/1`), the video uses a **variable frame rate (VFR)**—common on phones, webcams, and security cameras that throttle down when nothing moves. Assuming `frame_number / 30` equals seconds in a VFR file quietly drifts your labels off by seconds or minutes. Transcoding incoming footage to a uniform constant-frame-rate (CFR) format—or sampling strictly by presentation timestamp (`pts`) rather than frame index—eliminates that drift:

```bash
# Normalize to constant 5 fps H.264 frames or JPEG extraction via ffmpeg
ffmpeg -i clip.mp4 -vf "fps=5" -q:v 2 frames/frame_%06d.jpg
```

Knowing the three main codecs you will encounter explains why hardware acceleration breaks across fleets:

- **H.264 (AVC):** The universal baseline. Nearly every CPU, GPU, browser, and phone decodes it in hardware, though older devices still choke on newer profiles (for example, 10-bit High Profile vs 8-bit Baseline Profile).
- **H.265 (HEVC):** Roughly 30 to 50 percent smaller files at matching visual quality, tangled in complex patent licensing pools. Modern GPUs and Apple devices decode it well, while cloud Linux containers and older server cards often fall back to slow software decoding unless licensed drivers are configured.
- **VP9 and AV1:** Royalty-free codecs—VP9 created by Google, and **AV1** developed by the Alliance for Open Media (a consortium including Google, Apple, Meta, Microsoft, Netflix, Amazon, Intel, and NVIDIA). AV1 delivers top-tier compression and now enjoys widespread hardware decode on modern phones, browsers, and recent GPUs, though encoding remains heavier and older data-center GPUs still fall back to CPU decoding.

Standardizing wild incoming footage into one known codec and constant frame rate at ingestion (often H.264 CFR or pre-decoded sharded clips) pays for itself the first time your cluster stops stalling.

### A note on synchronizing video with other sensors

Video rarely lives alone in robotics, industrial monitoring, or autonomous systems—and combining modalities brings a timing trap worth flagging before Chapter 18 covers time-series clocks in full. An autonomous-vehicle team fused five sensors into one model assuming all five updated on the same tick. In reality, the camera ran at 30 Hz, LIDAR at 10 Hz, radar at 13 Hz, GPS at 1 Hz, and microphones continuously at 48 kHz. Every time the 1 Hz GPS ticked, the fusion layer saw the car jump 30 meters instantaneously and thought it was teleporting.

Before committing to a multimodal pipeline, run a sanity check: build the single-modality baseline first. Teams routinely spend six months aligning video, audio, and text only to find that text alone hits 72 percent accuracy while the fragile multimodal stack hits 73 percent. Add a second modality only after you can align timestamps honestly and prove it beats the simpler baseline.

---

## 16.6 Domain-Specific Imaging: Medical, Satellite, and Scientific

Consumer photography tricks—8-bit RGB channels, aggressive JPEG compression, ImageNet normalization—quietly ruin medical, geospatial, and scientific imaging.

### Medical imaging (DICOM and bit depth)

A CT scanner does not take an 8-bit JPEG photo (integers from 0 to 255). It saves **DICOM** files (`.dcm`) holding 12-bit or 16-bit measurements calibrated in **Hounsfield units**—a physical density scale where air is `-1000`, water is `0`, soft tissue sits roughly between `+20` and `+80`, and dense bone sits above `+1000`.

Convert that scan naively into an 8-bit PNG by min-max scaling `-1000..+2000` down to `0..255`, and the entire 60-unit range separating healthy tissue from a subtle tumor gets crushed into just *five* gray levels. Radiologists avoid that loss through **windowing**: clipping the Hounsfield range to a narrow window around the organ of interest (say, a lung window or a soft-tissue window) before scaling to display or feed a network. Also remember that DICOM headers contain protected health information (patient name, date of birth, medical record number) that must be de-identified at ingestion—and pixel areas themselves sometimes have patient names burned directly into the corner of ultrasound frames.

```python
import pydicom  # third-party library for medical DICOM files

ds = pydicom.dcmread("ct_slice.dcm")
hu = ds.pixel_array.astype("float32") * ds.RescaleSlope + ds.RescaleIntercept
```

### Satellite and aerial imagery (GeoTIFF and extra bands)

A satellite image from Sentinel-2 or Landsat is not a 3-channel RGB snapshot. It arrives as a **GeoTIFF** carrying 4 to 13+ spectral bands—red, green, blue, near-infrared (critical for measuring plant health), short-wave infrared, thermal—often at 12-bit or 16-bit depth, paired with a **coordinate reference system (CRS)** mapping every pixel corner to latitude and longitude on Earth.

Opening a GeoTIFF with standard Pillow drops the extra spectral bands and throws away the geographic projection. Use `rasterio` to keep every band and spatial coordinate intact, and watch for cloud cover, shadows, and seasonal sun-angle shifts (the geospatial equivalents of missing data and drift):

```python
import rasterio  # third-party library for geospatial rasters

with rasterio.open("field_tile.tif") as src:
    bands = src.read()     # shape: (num_bands, height, width)
    crs = src.crs          # map projection metadata
```

### Scientific and microscopy imaging

Microscopes and astronomy sensors write 16-bit TIFF or FITS arrays where raw pixel intensity reflects physical photon counts, not perceptual brightness. Never auto-contrast or JPEG-compress scientific images before modeling: JPEG's 8×8 block compression destroys sub-pixel edges and alters intensity ratios, and per-image min-max scaling erases real brightness differences between a bright control slide and a dim experimental slide. Normalize against instrument calibration frames (dark-frame and flat-field correction) rather than stretching each image independently.

---

## 16.7 The Storage Reality Check: Why Your 1TB Dataset is Actually 15TB

Multimedia projects consistently blow past storage budgets by an order of magnitude because teams budget for the *raw files* instead of the *working pipeline*.

Start with 1 TB of original product images. Over a normal six-month modeling cycle, your storage bucket quietly multiplies into:

- **Original raw files:** 1 TB (keep untouched so you can rebuild when a bug surfaces)
- **Resized copies for multiple input resolutions (`224`, `384`, `512`):** 3 TB
- **Preprocessed / normalized tensor caches:** 3 TB
- **Offline augmented copies (if materialized instead of on-the-fly):** 5 TB
- **Pretrained embedding caches:** 0.5 TB
- **Quarantined bad/corrupted files for debugging:** 0.5 TB
- **Experiment checkpoints and intermediate outputs:** 1.5 TB
- **"Quick safety backup" before a migration:** 1 TB

That 1 TB dataset now occupies **15.5 TB** on disk.

Video multiplies even faster. Take one day of 1080p security footage totaling 5 TB of raw camera files. Add transcoded constant-frame-rate copies (15 TB), extracted keyframes (1 TB), cropped motion clips (2 TB), embedding caches (0.5 TB), and backups (5 TB), and a single day consumes **28.5 TB**. Keep a rolling 30-day retention window and you are holding **855 TB**. At standard AWS S3 pricing ($0.023/GB/month), 855 TB costs roughly **$19,700 per month** in storage alone—before you pay $0.09/GB in cross-region or internet egress if your training GPUs sit outside the same cloud region.

The rough order-of-magnitude comparison across modalities shows why tabular habits break on media:

| Data Type | "Small" Dataset | Typical Raw Size | Working Pipeline Footprint |
| --- | --- | --- | --- |
| Text | 1M documents | ~5–10 GB | ~20–50 GB |
| Images | 1M photos (1080p JPEG) | ~500 GB–1.5 TB | ~5–15 TB |
| Audio | 1,000 hours (16 kHz WAV) | ~115 GB | ~500 GB–1 TB |
| Video (compressed H.264) | 100 hours (1080p, ~8 Mbps) | ~360 GB | ~3–15 TB (with transcodes & frames) |
| Video (4K H.264/HEVC) | 100 hours (4K, ~35 Mbps) | ~1.6 TB | ~15–60 TB (with transcodes & frames) |

Four practical habits keep multimedia storage and throughput under control:

- **Budget 5x to 10x raw size from day one**, and put lifecycle expiration policies on intermediate caches so last quarter's abandoned experiment does not bill you forever.
- **Augment on the fly, cache deterministic prep.** Never materialize 5x augmented image copies on disk; run random flips and color jitter in the dataloader CPU workers, and cache only expensive deterministic steps (like decoding video clips or extracting frozen backbone embeddings).
- **Pack millions of tiny files into sharded archives.** Reading two million individual 100 KB JPEGs straight from S3 or a shared filesystem murders throughput on metadata lookups. Packing images and labels into sequential `.tar` shards (the **WebDataset** pattern) or Parquet/Lance containers turns random small-file reads into fast sequential streaming.
- **Minimize lossy re-encoding.** Every time you decode a JPEG or H.264 clip and re-save it as another JPEG or H.264, compression artifacts compound and subtle metadata disappears. Read from immutable originals, apply transforms once, and write lossless intermediates (or exact tensors) when caching.

---

## Quick Wins: Four Things You Can Do This Week

**Audit magic bytes on 1,000 random files (15 min).** Run the `detect_format` + `img.verify()` script from Section 16.2 over a sample of your image bucket and count mismatches, corrupt files, and unexpected modes (`RGBA`, `CMYK`, `L`). Almost every unverified bucket turns up surprises.

**Save 20 post-preprocessing images back to PNG and look at them (15 min).** Pull 20 tensors right before they enter your model, undo normalization, save them to disk, and open them in a viewer. You will spot OpenCV BGR color swaps, sideways EXIF rotations, broken aspect-ratio squashing, and destructive augmentations in thirty seconds.

**Run `ffprobe` on 20 random video files (10 min).** Print `codec_name`, `r_frame_rate`, and `avg_frame_rate` across a sample of your video archive. If codecs vary or `r_frame_rate` and `avg_frame_rate` disagree, fix ingestion normalization before debugging your model.

**Check your bucket's storage multiplier (20 min).** Compare the byte size of your raw media prefix against the total size of all derived caches, resized copies, and experiment artifacts in the same project. Add lifecycle expiration rules to anything reproducible from raw files.

---

## Your Homework

### Exercise 1: Build an Ingestion Quarantine Gate (Time: ~45 minutes)

Write a small Python script (run via `uv run --with pillow python gate.py`) that scans a folder of mixed images, checks magic bytes, verifies decoding with `Image.verify()`, applies `ImageOps.exif_transpose`, converts embedded ICC profiles to sRGB, strips EXIF metadata, and writes a clean manifest CSV alongside a quarantine log for every rejected or re-oriented file. Run it on a real sample of user-uploaded or scraped images and inspect what gets quarantined.

### Exercise 2: Catch the Silent Preprocessing Bugs (Time: ~30 minutes)

Take one image from your dataset and pass it through a pretrained vision classifier three ways: properly preprocessed (`RGB` + exact model normalization), loaded via `cv2.imread` without `BGR -> RGB` conversion, and loaded without `ImageOps.exif_transpose` on a sideways phone photo. Record the top-5 predicted classes and confidence scores for all three. Seeing a confident wrong prediction with zero code errors makes the preprocessing contract concrete.

### Exercise 3: Measure Video Decode Overhead (Time: ~45 minutes)

Grab a 5-minute 1080p MP4 clip and time two extraction approaches: randomly seeking 200 frame indices via OpenCV (`cap.set(cv2.CAP_PROP_POS_FRAMES, i)`) versus extracting 200 evenly spaced frames sequentially with `ffmpeg`. Compare wall-clock runtime and inspect the resulting images for dropped frames or timestamp drift if the file is variable frame rate.

---

## Bridge to Chapter 17

Images and video forced you to peel back containers, codecs, color spaces, and metadata before you could even assemble a clean array of numbers. Every mistake happened silently: a swapped color channel or stripped rotation tag still looked like valid pixel integers to the neural network.

Chapter 17 moves to text and natural language, where raw input arrives as strings of characters instead of grids of pixels—and carries its own hidden layer of translation traps. Character encodings (UTF-8 versus Latin-1 mojibake), Unicode normalization, invisible whitespace, HTML residue, and tokenization choices decide what words your model thinks exist before training even begins. Just as a vision model never sees a "red dress" without an honest color space, a language model never sees "words" at all—only the token IDs your preprocessing pipeline hands it.

---

*P.S. — Whenever a computer vision model underperforms, look at twenty preprocessed inputs *after* your dataloader transforms them, right before they hit the first layer of the network. Half the time you will not need a bigger model or another week of hyperparameter tuning. You will see twenty blue-tinted, upside-down, squashed squares staring back at you, and you will fix the bug before lunch.*

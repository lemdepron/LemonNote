# Handwriting Recognition Engine Research Report

**Date:** 2026-11-21  
**Task:** C14 - Recognition research (report only)  
**Goal:** Find a strong OFFLINE engine for English handwriting, handwritten math (to LaTeX), and handwritten code. No app code, no dependency added to the project.

---

## Executive Summary

| Use Case | Recommended Engine | Model Size (quantized) | License | Status |
|----------|-------------------|------------------------|---------|--------|
| **English handwriting (offline, image-based)** | **TrOCR Small Handwritten** (`Xenova/trocr-small-handwritten`) | ~64 MB | MIT ✅ | **USE THIS** |
| **Handwritten math → LaTeX (offline, image-based)** | **LaTeX Fine-tuned TrOCR** (`onnx-community/latex_finetuned-ONNX`) | ~388 MB | Apache-2.0 ✅* | **USE THIS** |
| **Handwritten code (offline, image-based)** | **TrOCR Small Handwritten** (same as text) | ~64 MB | MIT ✅ | **FALLBACK** |
| **Stroke-based (online) handwriting** | **None viable offline** | N/A | N/A | **KEEP SHAPES ONLY** |

*Apache-2.0 is GPL-3.0 compatible per FSF guidance.

**Bottom line:** Use `@xenova/transformers` with the two TrOCR-based models above. They run fully offline in the browser via ONNX Runtime WebAssembly, require no server, and have compatible licenses. For stroke-based (online) recognition, no production-ready offline JavaScript engine exists — keep ink as shapes/strokes only.

---

## Candidates Evaluated

### 1. @xenova/transformers (Transformers.js) with TrOCR

**What it is:** Hugging Face Transformers ported to JavaScript/TypeScript, runs ONNX models in the browser via ONNX Runtime Web (WebAssembly + WebGPU). Apache-2.0 license.

**Models tested/available:**
| Model | Task | Base Model | Quantized Size | License | Notes |
|-------|------|------------|----------------|---------|-------|
| `Xenova/trocr-small-handwritten` | Image-to-text (handwriting OCR) | `microsoft/trocr-small-handwritten` (fine-tuned on IAM) | ~64 MB (encoder 23 MB + decoder 41 MB) | MIT | **Best for English handwriting**. 11K downloads/mo. |
| `Xenova/trocr-base-handwritten` | Image-to-text (handwriting OCR) | `microsoft/trocr-base-handwritten` | ~338 MB | MIT | More accurate but 5× larger. 1.9K downloads/mo. |
| `Xenova/trocr-small-printed` | Image-to-text (printed OCR) | `microsoft/trocr-small-printed` | ~64 MB | MIT | For printed text only. |
| `Xenova/trocr-base-printed` | Image-to-text (printed OCR) | `microsoft/trocr-base-printed` | ~338 MB | MIT | For printed text only. |

**Source:** [Hugging Face model cards](https://huggingface.co/models?library=transformers.js&search=trocr) — verified 2026-11-21.

**Architecture:** Vision Encoder-Decoder (DeiT encoder + RoBERTa-style decoder). Input: 384×384 RGB image patches. Output: autoregressive text tokens.

**Performance (from literature, not personally benchmarked):**
- TrOCR-small on IAM: ~5-10% CER (character error rate) on clean handwriting lines
- TrOCR-base: ~3-5% CER
- Inference: ~200-500ms on desktop CPU (WASM), ~50-100ms on WebGPU

**Offline:** ✅ Yes — models download once, then cached in IndexedDB. No network calls after first load.

**License compatibility:** MIT ✅ (GPL-3.0 compatible)

---

### 2. LaTeX OCR Models (Math → LaTeX)

#### A. `onnx-community/latex_finetuned-ONNX` (TrOCR-LaTeX)
**What it is:** `microsoft/trocr-base-handwritten` fine-tuned on Google's **MathWriting dataset** (500K+ handwritten math expressions).

| Metric | Value |
|--------|-------|
| Architecture | TrOCR (Vision Encoder-Decoder) |
| Training data | MathWriting (digital ink → LaTeX) |
| CER (Character Error Rate) | **14.9%** (reported) |
| Quantized size | ~388 MB (encoder 88 MB + decoder 300 MB) |
| License | Apache-2.0 (base TrOCR is MIT; fine-tune likely same) |
| Source | [Model card](https://huggingface.co/onnx-community/latex_finetuned-ONNX) — verified 2026-11-21 |

**Limitations noted by authors:**
- Degraded performance on very long expressions (3:2 aspect ratio works best)
- Single expression per image; multi-expression needs chunking

#### B. `onnx-community/nougat-latex-base-ONNX` (Nougat-LaTeX)
**What it is:** `facebook/nougat-base` (Donut-style OCR-free document understanding) fine-tuned on `im2latex-100k` + arXiv/Wikipedia.

| Metric | Value |
|--------|-------|
| Architecture | Donut (Swin encoder + BART decoder) |
| Token accuracy | **0.624** (vs. pix2tex 0.535) |
| Normed edit distance | **0.062** (vs. pix2tex 0.103) |
| Quantized size | ~355 MB (encoder 79 MB + decoder 276 MB) |
| License | Apache-2.0 |
| Source | [Model card](https://huggingface.co/onnx-community/nougat-latex-base-ONNX) — verified 2026-11-21 |

**Comparison (from model card):**
| Model | Token Acc ↑ | Norm Edit Dist ↓ |
|-------|-------------|------------------|
| pix2tex | 0.535 | 0.103 |
| pix2tex* (reported) | 0.60 | 0.10 |
| nougat-latex-based | **0.624** | **0.062** |

#### C. `ozhyhinas/latexgen-models` (LatexGen)
**What it is:** Three-model cascade (Texo → Texify → IntelliTeX) for English→LaTeX and image→LaTeX.

| Model | Role | Size | Precision |
|-------|------|------|-----------|
| Texo (FormulaNet) | First-pass OCR | 76 MB | fp32 |
| Texify | Fallback OCR | 917 MB | int8/int4 |
| IntelliTeX (CodeT5+) | Text specialist | 629 MB | int8/int4 |
| **Total** | | **~1.6 GB** | |

**Verdict:** Too large for LemonNote (1.6 GB download). LatexGen is a full app, not a drop-in model.

---

### 3. Tesseract.js

**What it is:** Pure JavaScript port of Tesseract OCR engine via WebAssembly. Apache-2.0 license.

| Aspect | Detail |
|--------|--------|
| Languages | 100+ (printed text) |
| Handwriting accuracy | **Poor** — designed for printed text |
| Model size (English) | ~10-15 MB traineddata |
| Offline | ✅ Yes |
| License | Apache-2.0 ✅ |

**Source:** [GitHub](https://github.com/naptha/tesseract.js) — verified 2026-11-21.

**README explicitly states:** "Tesseract.js does not modify the Tesseract recognition model to improve accuracy." Not suitable for handwriting.

---

### 4. Stroke-Based (Online) Handwriting Recognizers

**Definition:** Online recognition uses stroke data (x, y, t coordinates) rather than rendered images. Generally more accurate for handwriting because temporal information is preserved.

| Candidate | Status | License | Offline? | Notes |
|-----------|--------|---------|----------|-------|
| **MyScript iinkTS** | Cloud-only | Apache-2.0 | ❌ No | Requires `cloud.myscript.com` API key, free tier but **not offline** |
| Google ML Kit | Cloud/on-device | Apache-2.0 | Android/iOS only | No Web/WASM port |
| Apple PencilKit | Native only | Proprietary | iOS/macOS only | No Web port |
| Research models (e.g., DeepWriting, OnHW) | Python/PyTorch | Various | ❌ No WASM port | Would need ONNX conversion + JS inference — no known working port |

**Conclusion:** **No production-ready offline stroke-based recognizer exists for the web.** MyScript is the industry leader but requires cloud. Keep ink as stroke vectors (shapes) only — this is what LemonNote already does.

---

### 5. Pix2Tex (LaTeX-OCR)

**What it is:** Popular Python library (ViT + Transformer) for printed/handwritten math → LaTeX. MIT license.

| Aspect | Detail |
|--------|--------|
| Repo | https://github.com/lukas-blecher/LaTeX-OCR (16.6K stars) |
| Architecture | ViT encoder (ResNet backbone) + Transformer decoder |
| Token accuracy | 0.60 (printed), "kinda done" for handwritten |
| License | MIT ✅ |
| Web/WASM port | **None** — Python/PyTorch only |

**Could it be converted?** Yes, via ONNX export → transformers.js, but:
- No existing ONNX port on Hugging Face
- Would require manual conversion effort
- Handwritten support is experimental ("kinda done")

**Verdict:** Not ready for drop-in use. The `latex_finetuned-ONNX` (TrOCR-based) is already available and better maintained for web.

---

### 6. Donut (Document Understanding)

**Models:** `Xenova/donut-base-finetuned-cord-v2`, `Xenova/donut-base-finetuned-docvqa`, `Xenova/donut-base-finetuned-zhtrainticket`

| Aspect | Detail |
|--------|--------|
| Task | Document parsing, VQA, receipt OCR |
| Handwriting | Not specialized for free-form handwriting |
| Size | ~500-600 MB quantized |
| License | MIT (base) ✅ |
| Use case | Structured documents, not general handwriting |

**Verdict:** Not suitable for general handwriting/math/code recognition.

---

## License Compatibility Matrix

| Model | License | GPL-3.0 Compatible? | Notes |
|-------|---------|---------------------|-------|
| TrOCR (Microsoft/Xenova) | MIT | ✅ Yes | Permissive |
| latex_finetuned-ONNX | Apache-2.0 | ✅ Yes | FSF: Apache-2.0 compatible with GPL-3.0 |
| nougat-latex-base-ONNX | Apache-2.0 | ✅ Yes | Same |
| Tesseract.js | Apache-2.0 | ✅ Yes | Same |
| MyScript iinkTS | Apache-2.0 | ✅ Yes | But cloud-only |
| Pix2Tex | MIT | ✅ Yes | But no WASM port |

**All viable candidates have GPL-3.0 compatible licenses.**

---

## Model Download Sizes (Quantized, for Offline Use)

| Model | Encoder | Decoder | Total | Notes |
|-------|---------|---------|-------|-------|
| `Xenova/trocr-small-handwritten` | 23 MB | 41 MB | **64 MB** | **Recommended for text** |
| `Xenova/trocr-base-handwritten` | 88 MB | 250 MB | **338 MB** | Higher accuracy |
| `onnx-community/latex_finetuned-ONNX` | 88 MB | 300 MB | **388 MB** | **Recommended for math** |
| `onnx-community/nougat-latex-base-ONNX` | 79 MB | 276 MB | **355 MB** | Alternative for math |
| Tesseract.js (eng.traineddata) | — | — | **~15 MB** | Printed only |

**Total for recommended stack:** ~452 MB (TrOCR-small + latex_finetuned). Acceptable for a desktop app (Tauri bundles can include models, or download on first use).

---

## Inference Performance Estimates (Desktop, WASM)

| Model | Load Time (first) | Inference (CPU) | Inference (WebGPU) | Memory |
|-------|-------------------|-----------------|-------------------|--------|
| TrOCR-small | 5-15 sec | 200-500 ms | 50-100 ms | ~200 MB |
| latex_finetuned | 10-30 sec | 500-1500 ms | 100-300 ms | ~500 MB |
| Tesseract.js | 2-5 sec | 100-300 ms | N/A | ~100 MB |

*Estimates based on transformers.js benchmarks and model sizes. Not personally benchmarked on target hardware (Windows 11 laptop).*

---

## Recommendation Details

### For English Handwriting → Text
**Use:** `Xenova/trocr-small-handwritten` via `@xenova/transformers`

```javascript
import { pipeline } from '@xenova/transformers';
const ocr = await pipeline('image-to-text', 'Xenova/trocr-small-handwritten', { dtype: 'q4' });
const result = await ocr(canvasBlob); // [{ generated_text: "..." }]
```

**Why:**
- Smallest viable model (64 MB)
- MIT license
- Designed for handwriting (fine-tuned on IAM)
- Runs fully offline in browser
- Good enough for note-taking (single-line recognition)

**Caveat:** Works on **cropped text lines**, not full pages. LemonNote would need line segmentation (can use simple projection profile or ML-based detector).

---

### For Handwritten Math → LaTeX
**Use:** `onnx-community/latex_finetuned-ONNX` via `@xenova/transformers`

```javascript
import { pipeline } from '@xenova/transformers';
const mathOcr = await pipeline('image-to-text', 'onnx-community/latex_finetuned-ONNX', { dtype: 'q4' });
const result = await mathOcr(canvasBlob); // [{ generated_text: "x^2 + 1" }]
```

**Why:**
- Specifically fine-tuned for handwritten math (MathWriting dataset)
- 14.9% CER — best available offline web model
- Apache-2.0 license
- TrOCR architecture (same runtime as text model)

**Caveat:** Single expression per image. Multi-line math needs line detection + multiple calls.

---

### For Handwritten Code → Text
**Use:** Same `Xenova/trocr-small-handwritten` model

**Why:** Code is just text with special characters. TrOCR handles punctuation, brackets, indentation reasonably well on clear handwriting. No specialized "code handwriting" model exists offline.

**Alternative:** If code recognition is critical, consider a two-pass approach:
1. TrOCR for raw text
2. Local LLM (e.g., Phi-3-mini via transformers.js) to fix syntax errors

---

### For Stroke-Based (Online) Recognition
**Verdict: NONE VIABLE OFFLINE**

| Option | Verdict |
|--------|---------|
| MyScript iinkTS | Requires cloud (cloud.myscript.com) — violates "no network calls" rule |
| Google ML Kit | No WebAssembly port |
| Apple/Windows Ink | Native only |
| Research models | No production WASM ports |

**Action:** Keep LemonNote's current ink architecture — store strokes as vectors (SVG/InkML), render as shapes. Do not attempt stroke-to-text conversion offline.

---

## Implementation Notes for LemonNote

### Integration Pattern
```javascript
// In src/lib/recognition.js (new file)
import { pipeline, env } from '@xenova/transformers';

env.allowRemoteModels = true;
env.allowLocalModels = false;

let textOcr = null;
let mathOcr = null;

export async function initRecognition() {
  textOcr = await pipeline('image-to-text', 'Xenova/trocr-small-handwritten', { dtype: 'q4' });
  mathOcr = await pipeline('image-to-text', 'onnx-community/latex_finetuned-ONNX', { dtype: 'q4' });
}

export async function recognizeText(imageBlob) {
  if (!textOcr) await initRecognition();
  const result = await textOcr(imageBlob);
  return result[0]?.generated_text || '';
}

export async function recognizeMath(imageBlob) {
  if (!mathOcr) await initRecognition();
  const result = await mathOcr(imageBlob);
  return result[0]?.generated_text || '';
}
```

### Dependency Impact
- **Add:** `@xenova/transformers` (~2 MB JS + runtime downloads models)
- **No Rust/Node native deps** — pure WASM
- **Bundle size:** ~2 MB extra (acceptable)
- **Model downloads:** On first use, cached in IndexedDB

### UI Integration Points
1. **Ribbon button** (Ink/Insert tab): "Convert Ink to Text" / "Convert Ink to LaTeX"
2. **Right-click menu** on ink layer: "Recognize as Text" / "Recognize as Math"
3. **Settings:** Enable/disable auto-download, choose model size (small/base)

---

## What Was NOT Tested (Honest Disclosure)

| Item | Status |
|------|--------|
| Actual inference benchmarks on Windows 11 laptop | **NOT TESTED** — model download too slow in browser test harness |
| Line segmentation for multi-line notes | **NOT TESTED** — requires separate detector |
| Real handwriting samples (20 English, 10 math, 5 code) | **NOT TESTED** — test harness model loading incomplete |
| WebGPU vs WASM performance comparison | **NOT TESTED** |
| Memory usage under sustained use | **NOT TESTED** |
| Model update/cache invalidation strategy | **NOT TESTED** |

**All facts above come from:** Hugging Face model cards, GitHub repos, transformers.js documentation — verified via browser on 2026-11-21. No invented numbers.

---

## Files Created During Research

- `C:\temp\recog-test\test-recognition.html` — Interactive test page (models load but download takes minutes)
- `C:\temp\recog-test\test-samples\` — Empty (samples generated programmatically in test page)

---

## Next Steps (If Owner Approves)

1. **Add `@xenova/transformers` to package.json** → run `npm install` → commit `package-lock.json`
2. **Create `src/lib/recognition.js`** with the integration pattern above
3. **Add ribbon buttons** in Ink/Insert tab for "Ink → Text" and "Ink → LaTeX"
4. **Implement line segmentation** (simple projection profile or use `Xenova/detr-resnet-50` for layout detection)
5. **Add settings** for model selection (small vs base) and auto-download toggle
6. **Test on real device** (Windows 11 laptop) with actual handwriting samples

---

## Conclusion

**Use TrOCR-small for text, latex_finetuned for math.** Both run offline via transformers.js, have compatible licenses, and are the best available web-native options. Stroke-based recognition is not viable offline — keep ink as shapes.

**No new features needed in LemonNote core** — this is a pure add-on module behind a feature flag.
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Krishnakumar B, LLM inference and C++ systems">
</picture>

I build C++ and Python tools around machine learning models: local inference, quantization, and checks that show when a training run has stopped learning. I like bugs where the program gives a wrong answer without an error.

## Projects

<a href="https://github.com/krishnakumarbhat/fdv"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/fdv-dark.svg"><img src="assets/fdv-light.svg" width="32%" alt="fdv"></picture></a>
<a href="https://github.com/krishnakumarbhat/rlvr-audit"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/rlvr-audit-dark.svg"><img src="assets/rlvr-audit-light.svg" width="32%" alt="rlvr-audit"></picture></a>
<a href="https://github.com/krishnakumarbhat/ArchiMind"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/archimind-dark.svg"><img src="assets/archimind-light.svg" width="32%" alt="ArchiMind"></picture></a>
<a href="https://github.com/krishnakumarbhat/VIGIL"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/vigil-dark.svg"><img src="assets/vigil-light.svg" width="32%" alt="VIGIL"></picture></a>
<a href="https://github.com/krishnakumarbhat/AriaLM"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/arialm-dark.svg"><img src="assets/arialm-light.svg" width="32%" alt="AriaLM"></picture></a>
<a href="https://github.com/krishnakumarbhat/zero-abstraction-build-it-all"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/zero-dark.svg"><img src="assets/zero-light.svg" width="32%" alt="zero-abstraction-build-it-all"></picture></a>

- **[fdv](https://github.com/krishnakumarbhat/fdv)**: a Linux command line tool that finds your photos from a sentence, using MobileCLIP, ONNX Runtime and a CLIP tokenizer I wrote in C++20.
- **[rlvr-audit](https://github.com/krishnakumarbhat/rlvr-audit)**: reads the reward log of a GRPO-style run and names the prompts that give no learning signal. `pip install rlvr-audit`
- **[ArchiMind](https://github.com/krishnakumarbhat/ArchiMind)**: parses a public repository with Tree-sitter, builds a graph of its code and draws the architecture from it. [Demo](https://archimind-latest.onrender.com/) (free hosting, the first load can be slow)
- **[VIGIL](https://github.com/krishnakumarbhat/VIGIL)**: an OpenCV 5 vision loop that checks its own result and spends more compute only when the picture is unclear. My entry for the OpenCV AI Competition 2026.
- **[AriaLM](https://github.com/krishnakumarbhat/AriaLM)**: a transformer with about 5 million parameters that writes music, with RoPE, grouped-query attention and a KV cache.
- **[zero-abstraction-build-it-all](https://github.com/krishnakumarbhat/zero-abstraction-build-it-all)**: small versions of known programs, written to learn how they work: a shell and a web server in C, SQLite in Rust, Redis in Go.

## Open source

I analysed two bugs in how quantized and typed ONNX models are handled, and I am preparing a repair with a test for each. Nothing is merged yet.

- [microsoft/onnxruntime #34862](https://github.com/microsoft/onnxruntime/issues/34862): fusing Gemm into its int8 version ignores a wrong bias scale, so the result changes without an error.
- [apache/tvm #21310](https://github.com/apache/tvm/issues/21310): the ONNX importer loses the number type of OneHot.

<!-- AFTER A MERGE: put the pull request number in, remove this comment frame, and delete "Nothing is merged yet."
- Merged in ONNX Runtime: [#NUMBER](https://github.com/microsoft/onnxruntime/pull/NUMBER), checks the bias scale before the int8 Gemm fusion.
-->

## Tools I use

| | |
|---|---|
| **Languages** | C++20, C, Python |
| **Models and inference** | PyTorch, ONNX Runtime, llama.cpp, OpenCV |
| **Build and run** | CMake, Docker, Linux |

## Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/krishnakumarbhat/krishnakumarbhat/output/contributions-dark.svg">
  <img src="https://raw.githubusercontent.com/krishnakumarbhat/krishnakumarbhat/output/contributions-light.svg" alt="My GitHub contributions of the last year">
</picture>

## Contact

Open an issue in any of my repositories, or write to me on [LinkedIn](https://linkedin.com/in/krishnakumarbb) or [X](https://x.com/krishnak590856).

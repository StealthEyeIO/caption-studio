# Third-party components — Caption Studio

StealthEye's own code in this repo is MIT (see LICENSE). The bundled
third-party components below keep their own licences.

| Component | Version | Licence | Use |
|---|---|---|---|
| Transformers.js (@huggingface/transformers) | 4.3.2 | Apache-2.0 | Runs the Whisper models in the browser; bundled in app/. Full text: licenses/transformers-js-LICENSE |
| ONNX Runtime Web | 1.31.0-dev | MIT | The inference runtime under Transformers.js; its WebAssembly binaries are self-hosted in ort/. The installed package carried no licence file; MIT is the project's stated licence, as recorded on the live tool's licences page |
| Mediabunny | 1.66.5 | MPL-2.0 | Reads media files and writes the burned-in video; bundled in app/. MPL-2.0 is file-level: Mediabunny's own code remains under the MPL and its source is available from the Mediabunny project. Full text: licenses/mediabunny-LICENSE |
| Whisper models (onnx-community/whisper-tiny, whisper-base) | — | see note | Downloaded at runtime from Hugging Face, not bundled in this repo |

Model licence note: the Whisper ONNX conversions derive from OpenAI Whisper
(MIT on GitHub); the Hugging Face model cards list Apache-2.0 metadata. The
licence attached to the exact files you download governs them.

Captions and videos you produce are yours; the library licences do not
attach to them.

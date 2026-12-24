# Caption Studio

Free captions in the browser: transcribe audio or video on the device with Whisper models, edit the segments, and export SRT, VTT or TXT, or burn the captions into the video. No watermark and no upload; the media never leaves the device. Speech models are downloaded from Hugging Face the first time they are used and cached on the device.

Live version: https://stealtheye.io/caption-studio/?utm_source=github&utm_medium=oss&utm_campaign=caption-studio

## Run it

Serve this folder with any static file server and open it in a browser:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000. The tool uses ES modules, Web Workers and
WebAssembly, so it needs http(s), not a file:// page. Everything runs on the
device. No build step, no backend, no account.

## Licence

StealthEye's own code is MIT — see LICENSE. Bundled third-party components
keep their own licences — see THIRD-PARTY-LICENSES.md.

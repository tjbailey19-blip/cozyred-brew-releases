# Brew releases

What Brew.app reads from the internet, and nothing else. No code lives here.

- `appcast.xml`: the update feed Brew checks once a day (Sparkle). Each version's notarized zip is an asset of its GitHub release, signed with Brew's update key.
- `notes/`: each version's release notes.
- `revoked.json`: the invite codes that are turned off, signed with Brew's invite key. Brew downloads it with a plain request that sends nothing about you or your projects.

## Getting started

**What Brew needs.** A Mac with Apple silicon, macOS 14 or later, Adobe Premiere Pro 25.6 or later, and 10 GB free. Creative Cloud signed in with the account that pays for your Premiere, so Premiere opens. An internet connection the first time Brew opens (it downloads the transcription model, about 1.6 GB, once) and whenever it reads a recording with Claude. Your recordings never leave your Mac; only the words of the transcript go to Anthropic, under the key you were given. If you tick Share with Cozyred under Details (off until you do), Brew also sends Cozyred your choices and the words kept or cut, never video or audio.

**Two things you were sent.** Paste the Claude key and the invite code you were sent. Both came with your invite, from the person who invited you; keep the message that holds them, and paste each one whole when the first screen asks. Brew keeps the key in your Mac's Keychain and uses it only for your own requests; it is covered for you in the beta. If you have a Claude key of your own, it comes from console.anthropic.com.

**Install.** Download the newest `Brew-<version>.zip` from this repository's Releases page, double-click it to unzip, drag Brew into your Applications folder, and open it from there (opened from Downloads, Brew asks to be moved first). macOS asks once whether to open an app downloaded from the internet. Brew has no window: a cup appears in the menu bar at the top right of the screen.

**The first screen.** It opens in your browser, checks your Mac, downloads the model, and asks for your Claude key and your invite code; press Keep. When it says Brew is ready, you are done with the browser: close that tab, everything else happens in Premiere.

**Where the panel is.** Brew puts its own panel into Premiere Pro. Open Premiere and a project, then open the panel from Window → UXP Plugins → Brew. The first time it opens as a floating window; drag it beside your timeline, or leave it: after your first episode, with Premiere closed, Brew docks it beside the timeline for the next time.

**In the panel.** Press Choose your episode folder and pick the folder with the episode's camera and mic files. Brew reads it and shows what it is doing, with the time left; the cup at the top is blue while Brew works, green when Brew is ready and red when something stopped. When the ready shorts appear, click one to put it in your timeline; or pick a beat, type a length if you want one, and press Make the cut. To find a moment you remember, type a few of its words into Search what was said and click the sentence; Whole beat puts that whole beat in your timeline. Cut in Premiere as you always do; press Done with this short when you are, or just move on: Brew keeps your version on its own. A short's captions arrive as caption items on your sequence's captions track, so you edit the words in Premiere; if Premiere doesn't make the track, the panel says to drag the captions from the Brew bin onto your timeline. Once the beats show, the panel has two tabs, Shorts and Full episode. The Full episode tab shows the episode's length, its chapters and beats and your show's files: press Cut the full episode there and the whole episode lands as one sequence, the two-shot on one track, the close-ups on another where they are up, each mic on its own track. The camera changes the way your own finished episodes do: Brew learns that from them, on your Mac, and looks at the picture to see who each close-up shows; a recording with one sound for everyone gets its cameras switched too. Brew cuts nothing inside the show, only what comes before it opens and after it ends: the few moments most worth a look are marked on your timeline (a Restart, the longest Dead air) for you to act on, and a report beside the timeline lists them and how many more Brew noted. After Done with this cut, the tab asks how many hours the episode took you; Skip is always there. Under Details, Your show holds your show's name, Show opens with (the words the host opens every episode with: the full episode starts there), its intro clip, end card and watermark, each chosen from any folder, with the watermark's size and corner: Brew places them on the full episode. Every cut lands with one Look clip at the top of its cameras. With one of Brew's cuts open, the panel shows a Look row under Done: click a name to put that look on the cut, or No look to take it off; the names are Premiere's own LUTs and any LUT file you have used, and Brew lands a show's next cut with the look you last left on one of its cuts. If you set your look as a LUT on the footage itself, Brew reads it from your saved project and a new cut lands with it on the Look clip, once; No look takes it off in one click and stays the show's choice. You can still pick a LUT on the Look clip yourself in Lumetri Color, and Undo takes a click back. Under a full episode the button reads Done with this cut. Under Details, below Share with Cozyred, Learn from my past episodes: Brew listens to the episodes you already finished, on this Mac, and maps them with your Claude key, to learn how you cut. Since 0.8.1 it learns from every episode you finished, on one camera or several, and finds footage you moved. It works only while your Mac is on power and you are away from it, and stops the moment you touch the Mac, choose a folder or make a cut; leave your footage drive plugged in. Since 0.8.2 it is easier on your Mac: it keeps your Mac awake only while it is learning and plugged in. Untick it any time and it stays off.

**Uninstall.** Click the cup in the menu bar and choose Uninstall Brew…: Brew moves itself to the Trash, takes its panel out of Premiere and forgets your Claude key. Uninstall and Remove Projects deletes its data folder too. If your Mac account isn't an administrator, Brew can't move itself: drag it from Applications to the Trash yourself.

## Brew 0.8.4: notices

Brew's own code is Cozyred's. These other programs and libraries ship inside Brew.app, each under its own licence and each with its licence text beside it in the app (paths from Brew.app/Contents). None of them is under the GPL.

### FFmpeg 9.0.2, LGPL 2.1 or later

Resources/bin/ffmpeg and ffprobe, which Brew runs as separate programs. Built from FFmpeg's own source with no GPL part (no --enable-gpl, no x264) and only macOS's own frameworks. The source is the tarball Brew's build pins: ffmpeg-9.0.2.tar.xz from https://ffmpeg.org/releases/ffmpeg-9.0.2.tar.xz (SHA-256 8c3850283eb25fa026482078a04051e0be17347b09ef81a0849bec15a96e002e), configured with --disable-autodetect --enable-videotoolbox --enable-audiotoolbox --enable-zlib --enable-bzlib --disable-doc --disable-ffplay --disable-network --disable-debug. If you want that source and cannot download it there, open an issue at https://github.com/tjbailey19-blip/cozyred-brew-releases/issues and it will be sent to you, for three years from this release. Its licence texts are in Resources/licenses/FFmpeg (COPYING.LGPLv2.1, LICENSE.md).

### soxr 1.1.0, LGPL 2.1 or later

The python-soxr package, with the libsoxr resampler inside it, in Resources/python/lib/python3.11/site-packages/soxr; its licence texts are in Resources/python/lib/python3.11/site-packages/soxr-1.1.0.dist-info/licenses (COPYING.LGPL, LICENSE-libsoxr.txt, LICENSE-PFFFT.txt). Its source is at https://github.com/dofuuz/python-soxr (the same version), libsoxr's with it; the same offer as FFmpeg's applies.

### OpenCV 4.14.0.94, Apache License 2.0

The opencv-python-headless package, built by Brew from the package's own source (opencv_python_headless-4.14.0.94.tar.gz, SHA-256 4afa2ea1214453648be88259f035712454faa9039b686de7753569ba8eec1577) with only the modules Brew uses (core, imgproc, imgcodecs, objdetect, the Python bindings) and none of the video libraries PyPI's wheels carry (which include GPL ones). Its licence texts are in Resources/python/lib/python3.11/site-packages/opencv_python_headless-4.14.0.94.dist-info (LICENSE.txt, LICENSE-3RD-PARTY.txt).

### Sparkle 2.10.0, MIT

Frameworks/Sparkle.framework, the updater; its licence text is in Resources/licenses/Sparkle/LICENSE.

### CAM++ voiceprint model, Apache License 2.0

Resources/models/3dspeaker_speech_campplus_sv_en_voxceleb_16k.onnx, 3D-Speaker's CAM++ speaker model (VoxCeleb, English) as k2-fsa's sherpa-onnx project serves it (https://github.com/k2-fsa/sherpa-onnx/releases/download/speaker-recongition-models/3dspeaker_speech_campplus_sv_en_voxceleb_16k.onnx, SHA-256 98daf9bcf1c8abf3db374fec4c27a5eda7c58705bb3f180d057b085a72a88bb5), which Brew runs on the Mac to tell two voices apart where a recording has no mic per person; the Apache License 2.0 text is in Resources/licenses/CAM++/LICENSE.

### Python 3.11.17, PSF License 2.0

Resources/python, python-build-standalone's build (release 20261013); its licence text, with those of the libraries it bundles, is Resources/python/lib/python3.11/LICENSE.txt.

### Every Python package in Brew

From backend/requirements.lock, each at the version named, each with its own licence text in its .dist-info folder under Resources/python/lib/python3.11/site-packages:

| package | version | licence |
|---|---|---|
| aiohappyeyeballs | 2.7.1 | PSF-2.0 |
| aiohttp | 3.14.5 | Apache-2.0 AND MIT |
| aiosignal | 1.4.0 | Apache-2.0 |
| annotated-doc | 0.0.5 | MIT |
| annotated-types | 0.8.0 | MIT |
| anthropic | 2.3.0 | Apache-2.0 |
| anyio | 4.15.1 | MIT |
| attrs | 26.1.0 | MIT |
| audioread | 3.1.0 | MIT |
| cbor2 | 6.1.5 | MIT |
| certifi | 2026.7.22 | MPL-2.0 |
| cffi | 2.1.1 | MIT-0 |
| charset-normalizer | 3.5.2 | MIT |
| click | 8.5.0 | BSD-3-Clause |
| cloudpickle | 3.1.2 | BSD-3-Clause |
| cryptography | 50.0.2 | Apache-2.0 OR BSD-3-Clause |
| decorator | 5.3.1 | BSD-2-Clause |
| docstring_parser | 0.18.0 | MIT |
| fastapi | 0.143.0 | MIT |
| filelock | 4.1.1 | MIT |
| frozenlist | 1.8.0 | Apache-2.0 |
| fsspec | 2026.9.0 | BSD-3-Clause |
| grpclib | 0.4.9 | BSD-3-Clause |
| h11 | 0.16.0 | MIT |
| h2 | 4.4.1 | MIT |
| hf-xet | 1.7.0 | Apache-2.0 |
| hpack | 4.2.0 | MIT |
| httpcore2 | 2.13.1 | BSD-3-Clause |
| httptools | 0.9.0 | MIT |
| httpx2 | 2.13.1 | BSD-3-Clause |
| huggingface_hub | 2.2.0 | Apache-2.0 |
| hyperframe | 6.1.0 | MIT |
| idna | 3.20 | BSD-3-Clause |
| Jinja2 | 3.1.6 | BSD |
| jiter | 0.18.0 | MIT |
| joblib | 1.6.0 | BSD-3-Clause |
| lazy-loader | 0.6 | BSD-3-Clause |
| librosa | 0.11.0 | ISC |
| llvmlite | 0.50.0 | BSD-2-Clause AND Apache-2.0 WITH LLVM-exception |
| markdown-it-py | 4.2.0 | MIT |
| MarkupSafe | 3.0.4 | BSD-3-Clause |
| mdurl | 0.1.2 | MIT |
| mlx | 0.32.3 | MIT |
| mlx-metal | 0.32.3 | MIT |
| mlx-whisper | 0.4.3 | MIT |
| modal | 1.6.1 | Apache-2.0 |
| more-itertools | 11.1.0 | MIT |
| mpmath | 1.3.0 | BSD |
| msgpack | 1.2.3 | Apache-2.0 |
| multidict | 7.1.0 | Apache-2.0 |
| mypy | 1.18.2 | MIT |
| mypy_extensions | 1.1.0 | MIT |
| narwhals | 2.27.1 | MIT |
| networkx | 3.6.1 | BSD-3-Clause |
| numba | 0.68.0 | BSD |
| numpy | 2.4.6 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 |
| opencv-python-headless | 4.14.0.94 | Apache-2.0 |
| opentelemetry-api | 1.45.1 | Apache-2.0 |
| OpenTimelineIO | 0.18.1 | Apache-2.0 |
| otio-cmx3600-adapter | 1.0.0 | Apache-2.0 |
| otio-fcp-adapter | 1.0.0 | Apache-2.0 |
| otio-fcpx-xml-adapter | 1.0.0 | Apache-2.0 |
| packaging | 26.3 | Apache-2.0 OR BSD-2-Clause |
| pathspec | 1.1.1 | MPL-2.0 |
| platformdirs | 4.13.0 | MIT |
| pooch | 1.9.0 | BSD-3-Clause |
| propcache | 0.5.4 | Apache-2.0 |
| protobuf | 7.36.2 | BSD-3-Clause |
| pyaaf2 | 1.7.1 | MIT |
| pycparser | 3.11 | BSD-3-Clause |
| pydantic | 2.14.1 | MIT |
| pydantic_core | 2.50.1 | MIT |
| Pygments | 2.21.0 | BSD-2-Clause |
| pyloudnorm | 0.2.0 | MIT |
| python-dotenv | 1.2.4 | BSD-3-Clause |
| PyYAML | 6.0.3 | MIT |
| regex | 2026.9.29 | Apache-2.0 AND CNRI-Python |
| requests | 2.34.2 | Apache-2.0 |
| rich | 15.0.0 | MIT |
| ruff | 0.13.3 | MIT |
| scenedetect | 0.7.2 | BSD-3-Clause |
| scikit-learn | 1.9.1 | BSD-3-Clause |
| scipy | 1.17.1 | BSD |
| sherpa-onnx | 1.13.8 | Apache-2.0 |
| sherpa-onnx-core | 1.13.8 | Apache-2.0 |
| silero-vad | 6.2.3 | MIT |
| sniffio | 1.3.1 | MIT OR Apache-2.0 |
| soundfile | 0.14.0 | BSD-3-Clause |
| soxr | 1.1.0 | LGPL-2.1-or-later |
| starlette | 1.8.0 | BSD-3-Clause |
| sympy | 1.14.0 | BSD |
| synchronicity | 0.12.6 | Apache-2.0 |
| threadpoolctl | 3.7.0 | BSD-3-Clause |
| tiktoken | 0.14.0 | MIT |
| toml | 0.10.2 | MIT |
| torch | 2.14.1 | Apache-2.0 AND Apache-2.0 WITH LLVM-exception AND BSD-2-Clause AND BSD-3-Clause AND BSL-1.0 AND MIT |
| tqdm | 4.70.1 | MPL-2.0 AND MIT |
| truststore | 0.10.5 | MIT |
| types-certifi | 2021.10.8.3 | Apache-2.0 |
| types-toml | 0.10.8.20260518 | Apache-2.0 |
| typing-inspection | 0.4.4 | MIT |
| typing_extensions | 4.16.0 | PSF-2.0 |
| urllib3 | 2.8.0 | MIT |
| uvicorn | 0.54.0 | BSD-3-Clause |
| uvloop | 0.23.0 | MIT |
| watchfiles | 1.3.0 | MIT |
| websockets | 17.2 | BSD-3-Clause |
| yarl | 1.25.1 | Apache-2.0 |
| yt-dlp | 2026.10.21 | Unlicense |

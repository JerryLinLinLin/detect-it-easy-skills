# Upstream `docs/RUN.md` snapshot

- Source: [horsicq/Detect-It-Easy `docs/RUN.md`](https://github.com/horsicq/Detect-It-Easy/blob/e083a013a836b12972982d347d5f22052540675b/docs/RUN.md)
- Upstream commit: `e083a013a836b12972982d347d5f22052540675b`
- Retrieved: 2026-07-17
- License: MIT; see [UPSTREAM-LICENSE.txt](UPSTREAM-LICENSE.txt).

The content below is the upstream document verbatim.

---

# Instructions to run Detect It Easy

### Linux Package/Build

```bash
die [FileName] or diec [FileName] or diel [FileName]
```

### Portable version on Linux

Download an appImage file https://github.com/horsicq/DIE-engine/releases/download/Beta/Detect_It_Easy-3.22-x86_64.AppImage

Make the file executable

```bash
chmod +x Detect_It_Easy-3.22-x86_64.AppImage
```

Run it

```bash
./Detect_It_Easy-3.22-x86_64.AppImage
```

### Run with Docker

Here's how to use DIE with Docker:

```bash
docker/diec.sh [FileName]
```

# layoutrag

**Retrieve a caption, a footnote, or a figure box, and cite the coordinates.**

Stores PDF regions with page and box coordinates. A hit returns the region kind and the box, not just flat text.

Python 3.11 or newer. The standard library is the whole dependency list. No API keys.

## Test

```bash
python test_layoutrag.py
```

## API

`add_region`, `cite`

## License

MIT

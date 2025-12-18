# Upload of the Current Camera Image (`upload_image`)

This function uploads the **current image of an AllSky camera** to the server via FTP.  
It is designed to support **different AllSky interfaces** (Thomas Jacquin / INDI) and ensures that **PNG files are never stored on the server**.

---

## Purpose of the Function

- Unified server format: **`image.jpg`**
- Support for local **JPG and PNG** images
- Automatic **PNG → JPG conversion** before upload
- **Automatic cleanup** (no temporary files left behind)
- **Atomic upload**, so no partially written image is ever visible

---

## Supported Interfaces

| Interface | Local source files |
|---------|-------------------|
| Thomas Jacquin (standard) | `image.jpg` **or** `image.png` |
| INDI | `latest.jpg` **or** `latest.png` |

Regardless of the interface, the server will **always** receive the file  
`image.jpg`.

---

## Selecting the Correct Image File

If **both formats (JPG & PNG)** exist in the directory:

- the **newest file** is always selected  
- the decision is based on the file’s **modification time (`mtime`)**

Example:

- `image.jpg` → old  
- `image.png` → new  

➡️ **`image.png` is used**, then converted and uploaded.

---

## Handling PNG Files

PNG files are **never uploaded directly**.

Instead, the following process is used:

1. The PNG is converted locally into a **temporary JPG**
2. Transparency (alpha channel) is flattened cleanly onto **black**
3. Only the **temporary JPG** is uploaded
4. The temporary file is **deleted after upload**

➡️ **Only JPG files ever exist on the server**

---

## Upload Strategy (Atomic Upload)

To avoid corrupted or half-written images, the upload is performed atomically:

1. Upload to  
   ```
   image.jpg.tmp
   ```
2. Server-side rename to  
   ```
   image.jpg
   ```

This guarantees that the server always shows a **complete and valid image**.

---

## Function Signature

```python
upload_image(image_path: str = None) -> bool
```

### Parameters

| Name | Type | Description |
|-----|------|-------------|
| `image_path` | `str \| None` | Optional explicit path to the image file. If `None`, the path is determined automatically. |

---

## Return Value

| Value | Meaning |
|------|---------|
| `True` | Upload successful |
| `False` | File not found or FTP error |

---

## Dependencies

- `ftplib` (FTP upload)
- `Pillow` (required only for PNG → JPG conversion)

Install Pillow with:
```bash
pip install pillow
```

---

## Summary

✔ Supports JPG **and** PNG  
✔ Always selects the **newest available image**  
✔ PNG files **never reach the server**  
✔ Safe, atomic FTP upload  
✔ Unified server format across all cameras  

This function ensures that **different camera setups** are integrated reliably and consistently into the AllSkyKamera network.

# Live QR & Barcode Reader with Authorization Check

## Description
A real-time QR code and barcode reader that uses your webcam to scan codes, checks the decoded content against a whitelist file, and displays whether the code is **Authorized** or **Unauthorized** with a color-coded polygon overlay.

## How It Works
1. Captures live webcam frames
2. Decodes all QR codes and barcodes in each frame using `pyzbar`
3. Checks the decoded data against a local whitelist (`myDataFile.txt`)
4. Draws a polygon around each detected code — **green** for Authorized, **red** for Unauthorized
5. Displays the decoded text and authorization status on screen

## Installation
```bash
git clone https://github.com/bucks-hub/live-qr-barcode-reader
cd live-qr-barcode-reader
pip install -r requirements.txt
```

You may also need to install the `zbar` system library:
```bash
# macOS
brew install zbar

# Ubuntu/Debian
sudo apt-get install libzbar0
```

## Usage
1. Create your authorization whitelist file `myDataFile.txt` in the same directory:
   ```
   AUTHORIZED_CODE_1
   AUTHORIZED_CODE_2
   https://example.com/authorized-page
   ```
   Each line is one authorized entry. The decoded QR/barcode content must exactly match a line in this file.

2. Run the script:
   ```bash
   python QR_Reader.py
   ```

3. Point your webcam at any QR code or barcode. Press `q` to quit.

## Files
| File | Description |
|------|-------------|
| `QR_Reader.py` | Main script — webcam capture, decoding, authorization check, display |
| `myDataFile.txt` | Your whitelist of authorized codes *(create this yourself)* |

## Requirements
- Python 3.7+
- OpenCV (`cv2`)
- pyzbar
- zbar system library (see installation note above)

## Notes
- Supports all barcode types that `pyzbar` handles: QR Code, Code 128, EAN, UPC, Data Matrix, and more
- `myDataFile.txt` is not included — you must create it with your own authorized entries
- If `myDataFile.txt` is missing, the script will raise a `FileNotFoundError` — ensure it exists before running
- Easy to extend: swap the file-based whitelist for a database lookup or API call

## License
MIT License

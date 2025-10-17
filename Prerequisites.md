## 🛠️ Prerequisites

This application uses **Tesseract OCR** for optical character recognition (OCR) and **`pdftoppm`** (from the Poppler
utilities) to convert PDF pages into images. Both tools must be **installed and available in your system’s `PATH`**
before running the application.

---

### 🔹 Linux (Ubuntu / Debian)

Open a terminal and run:

```bash
# Update package list
sudo apt update

# Install Tesseract OCR (English language included by default)
sudo apt install tesseract-ocr

# Optional: Install additional language packs (e.g., German, French, Spanish)
sudo apt install tesseract-ocr-deu tesseract-ocr-fra tesseract-ocr-spa

# Install Poppler utilities (provides pdftoppm for PDF-to-image conversion)
sudo apt install poppler-utils
```

✅ Verify the installation:

```bash
tesseract --version        # Shows Tesseract version
pdftoppm -v                # Shows Poppler version
tesseract --list-langs     # Lists available OCR languages (e.g., eng, deu)
```

> 💡 **Note**: The English language model (`eng`) is included by default. Other languages must be installed separately (
> e.g., `tesseract-ocr-deu` for German).

---

### 🔹 Windows

#### Step 1: Install Tesseract OCR

1. Go to the **[Tesseract Windows installer page](https://github.com/UB-Mannheim/tesseract/wiki)** (recommended builds
   by UB Mannheim).
2. Download the latest **64-bit installer** (e.g., `tesseract-ocr-w64-setup-5.5.0.20241111.exe`).
3. Run the `.exe` file and follow the setup wizard.
4. **Important**:
    - During installation, **check the option “Add to PATH”** (or manually add the install directory to your system
      `PATH`).
    - **Do not install Tesseract into an existing folder that contains other files.** The uninstaller removes the *
      *entire installation directory**, including all its contents. Use the default path or a new empty folder.

   Default install path:
   ```
   C:\Program Files\Tesseract-OCR
   ```

5. (Optional) Select additional language packs during setup (e.g., **German**, **French**).  
   → Alternatively, download `.traineddata` files from
   the [tessdata repository](https://github.com/tesseract-ocr/tessdata) (compatible with Tesseract 4.0+) and place them
   in:
   ```
   C:\Program Files\Tesseract-OCR\tessdata
   ```

#### Step 2: Install Poppler (for `pdftoppm`)

1. Go to **[poppler-windows releases](https://github.com/oschwartz10612/poppler-windows/releases)**.
2. Download the latest `.7z` or `.zip` file (e.g., `poppler-24.08.0_x64.7z`).
3. Extract the archive to a folder such as:
   ```
   C:\poppler
   ```
4. Add the `bin` directory to your system `PATH`:
   ```
   C:\poppler\Library\bin
   ```

   **How to add to PATH on Windows 10/11**:
    - Press `Win + S`, search for **"Edit environment variables"** → open it
    - Under **System Variables**, find `Path` → click **Edit** → **New** → paste the path above → **OK**

#### Step 3: Verify the installation

Open a **new** Command Prompt (`cmd`) or PowerShell window and run:

```cmd
tesseract --version
pdftoppm -v
tesseract --list-langs
```

If these commands return version info and language lists, you’re all set!

---

## ▶️ Launch the Application

Once the prerequisites are installed, start the application as described in the main README:

```bash
java -jar app/pdf-to-text-ui.jar
```

> ⚠️ **Important**: Always open a **new terminal or IDE** after modifying the `PATH`, so the changes take effect.

---

## ❓ Common Issues

| Issue                                  | Solution                                                                                       |
|----------------------------------------|------------------------------------------------------------------------------------------------|
| `tesseract: command not found`         | Tesseract is not in `PATH` – verify installation and environment variables                     |
| `pdftoppm: command not found`          | Poppler is missing or not in `PATH`                                                            |
| Poor OCR accuracy for non-English text | Ensure the correct language is selected (e.g., `-l deu`) and the language pack is installed    |
| Empty output from PDFs                 | The PDF contains scanned images – OCR + Poppler are required (text-only PDFs work without OCR) |

---

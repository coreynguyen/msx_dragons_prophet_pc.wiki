# Wiki

## Dragon's Prophet File Formats and Importing Details

This wiki provides additional technical information, insights from community discussions, and detailed explanations related to importing 3D models and animations from *Dragon's Prophet* into 3ds Max using the provided MaxScripts.

### Dragon's Prophet 3D Models and Animations

#### Overview

*Dragon's Prophet* uses proprietary file formats for its 3D models and animations, primarily `.ros` and `.ras` files. Understanding these formats is crucial for effective importing and handling within 3ds Max.

#### File Formats

- **`.ros` Files:**
  - Contains 3D model data.
  - Separate files for static and skinned meshes.
  - May include animation data when containing skinned meshes.
  
- **`.ras` Files:**
  - Contains animation data.
  - Includes bone names and binary data representing bone transformations (position, rotation, scale) during animations.

- **`.idx` and `.p###` Files:**
  - `.idx` files are index files that list all assets within package files.
  - `.p###` files (e.g., `p000`, `p001`, etc.) are package files that store compressed asset data.
  - Compression algorithms used include modified LZMA and Crunch.

#### Compression Algorithms

- **LZMA:**
  - A compression algorithm used for some `.p###` files.
  - *Dragon's Prophet* uses a modified version of LZMA, making standard decompressors incompatible.

- **Crunch:**
  - Another compression algorithm used for certain textures (`.dds` files).
  - Not all DDS files are compressed using the same method.

#### Tools and Resources

- **IDXUnpacker.exe:**
  - A tool used to unpack `.idx` and `.p###` files.
  - Currently, it cannot decompress files due to unknown compression algorithms.
  - Some community members have created custom unpackers with partial support.

- **Bone Importer:**
  - Required for importing skinned meshes.
  - Must be run before importing skinned `.ros` files to ensure bones are correctly mapped.

#### Community Discussions

Below are key points and solutions from community threads regarding the import process:

1. **Importing `.ros` Files:**
   - Scripts may crash or consume excessive memory when importing `.ros` files with animations or additional details.
   - Ensure only compatible `.ros` files are selected (static vs. skinned).

2. **Skeleton Import:**
   - Skinned meshes require skeleton data.
   - Use the **Import Skeleton** button before importing a skinned mesh.
   - Alternatively, enable the automatic skeleton import toggle in the script.

3. **Handling Errors:**
   - Selecting the wrong type of `.ros` file (static vs. skinned) will throw errors.
   - Proper error handling is implemented to notify users of incorrect file selections.

4. **Compression Handling:**
   - Only LZMA and Crunch compression are partially supported.
   - Future updates may include support for additional compression algorithms.

5. **Sample Assets:**
   - Included `celer.7z` and `varg.7z` contain sample models and textures for testing the import functionality.
   - These samples help in verifying the compatibility and performance of the scripts.

6. **Performance Issues:**
   - Importing large `.ros` files can lead to long processing times.
   - Optimization efforts are ongoing to improve the speed and efficiency of the import process.

### IDX and Package File Structures

Understanding the structure of `.idx` and `.p###` files is essential for developing robust importers and unpackers.

#### `.idx` File Structure

- **Header (Bytes 0-23):**
  - Contains metadata about the package.

- **File Table Entries:**
  - Each entry is 33 bytes plus the file name.
  - **Bytes 0-11:** Unknown purpose.
  - **Bytes 12-15:** Offset within the package.
  - **Bytes 16-19:** Unknown purpose.
  - **Bytes 20-23:** Zipped size within the package (excluding the 28-byte header).
  - **Byte 24:** Package file number (`.p###` identifier).
  - **Bytes 25-28:** Unknown purpose.
  - **Bytes 29-32:** File name length.
  - **Following Bytes:** The file name itself.

#### `.p###` File Structure

- **Header (Bytes 0-3):**
  - Identifies the package file.

- **File Data:**
  - Each file within the package starts with a 28-byte header.
  - **CHeader Structure:**
    - **DWORD pZSize:** Compressed size.
    - **DWORD pUnknown1:** Unknown (often 1 or 2).
    - **DWORD pUnknown2:** Possibly a hash.
    - **DWORD pUnknown3:** Possibly another hash.
    - **DWORD pUnknown4:** Typically 4.
    - **DWORD pSize:** Uncompressed size.
    - **DWORD pBSize:** Compressed data block size.
  - **Compressed Data:**
    - Follows the header, size determined by `pBSize`.
    - Compression method is a modified LZMA.

### Importing Animations

- **`.ras` Files:**
  - Contain bone animation data.
  - The current script does not support importing `.ras` files directly.
  - Future updates may include animation import capabilities.

### Known Issues and Workarounds

- **Memory Consumption:**
  - Importing certain `.ros` files can lead to high memory usage.
  - Ensure sufficient system resources are available when importing large models.

- **Unsupported Features:**
  - Some `.ros` files with complex animations or additional data may not be supported.
  - Users may need to modify the scripts or use alternative tools for full compatibility.

- **Error Handling:**
  - The script includes basic error handling but may not cover all edge cases.
  - Users are encouraged to report bugs and provide sample files for troubleshooting.

### Future Developments

- **Automatic File Type Detection:**
  - Plans to enhance the script to automatically detect whether a `.ros` file is static or skinned, reducing user errors.

- **Expanded Compression Support:**
  - Adding support for additional compression algorithms used in `.p###` files.

- **Animation Importing:**
  - Developing functionality to import `.ras` animation files alongside meshes.

- **Performance Optimization:**
  - Improving the efficiency of the import process to handle larger files more effectively.

### Additional Resources

- **Community Forums:**
  - [Xentax Forum Thread on Dragon's Prophet](#) *(Replace `#` with the actual link if available)*

- **Tools:**
  - [IDXUnpacker.exe](https://drive.google.com/open?id=16oXbQqtgbNmVLWU) *(Ensure the link is correct and accessible)*

- **Sample Downloads:**
  - [Celer Assets](https://drive.google.com/open?id=1ys_nT_H6zFFs8-lj)
  - [Varg Assets](https://drive.google.com/open?id=1SBZU4_WoWawoLff1)

*Please ensure you have the necessary permissions and rights to use and distribute the game assets included in this repository.*

---

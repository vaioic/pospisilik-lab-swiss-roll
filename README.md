# OIC-295 Registration of Ki67 and H3K9me3 histology images (Pospisilik Lab)

The goal of this project is to register two large histology images of the same tissue (swiss rolls). The tissue was stained with two different markers, Ki67 and H3K9me3, and imaged separately. The images are aligned so that the stains can be compared pixel-by-pixel.

This is a project with Josef (Pospisilik Lab).

The main challenge is that the tissue is slightly deformed between the two images, so a simple translation does not fully correct the shift. To solve this, the H3K9me3 image (the moving image) is aligned to the Ki67 image (the target image) in two stages:

1. **Rotation and scale:** Rotation and scale differences are estimated using log-polar phase correlation and corrected.
2. **Non-rigid alignment:** The remaining local deformation is estimated using TV-L1 optical flow and corrected.

The registration functions are provided by the ``oic_toolkit`` package.

## Getting started

### Images

The code expects RGB brightfield images saved as OME-TIFF files. The two images of a sample must be named ``<sample>_Ki67_<id>.ome.tif`` and ``<sample>_H3K9me3_<id>.ome.tif`` and saved in the ``data`` folder next to the ``code`` folder. For example:

```
OIC-295 Josef/
├── code/
└── data/
    └── HETS_CR_HFD_LAC/
        ├── 30239_Ki67_267466.ome.tif
        └── 30239_H3K9me3_267412.ome.tif
```

To keep the processing time manageable, the images are currently downsampled by a factor of 4 when they are loaded.

### Prerequisites

- [Python](https://www.python.org/downloads/) version 3.13.7 or higher
- The ``oic-toolkit`` package. Clone or copy it to ``../../Toolboxes/oic-toolkit`` relative to this repository folder (the instructions below install it from there).

### Installation

1. Download or clone the GitHub repository
   ```bash
   git clone git@github.com:vaioic/pospisilik-lab-swiss-roll.git
   cd pospisilik-lab-swiss-roll
   ```

2. Create a python virtual environment
   ```bash
   python -m venv venv
   ```

3. Activate the virtual environment

   Windows:
   ```bash
   .\venv\Scripts\activate
   ```

   Linux/macOS:
   ```bash
   source venv/bin/activate
   ```

4. Install ``oic-toolkit``
   ```bash
   python -m pip install -e ../../Toolboxes/oic-toolkit
   ```

5. Install the dependencies using Pip
   ```bash
   python -m pip install -r requirements.txt
   ```

### Running the code

1. Start the virtual environment if it is not already active.

2. Edit the script ``register_images.py`` and change these values for your sample:
   - ``fn``: The name of the output file
   - ``output_path``: The folder to save the results in
   - The paths in ``target`` (the Ki67 image) and ``moving`` (the H3K9me3 image)

3. Run the script from the ``code`` folder (the paths are relative to this folder):
   ```bash
   python register_images.py
   ```

   A preview of the corrected image opens during the run. Close it to continue.

### Results

The code saves the following files in the output folder:

1. ``<fn>``: A 4-channel OME-TIFF containing the hematoxylin and DAB (color deconvolution) channels of both stains. The channels are named ``Ki67_H``, ``Ki67_D``, ``H3K9me3_H`` and ``H3K9me3_D``.
2. ``<fn>_merged.tif``: An overlay of the target image and the corrected moving image, for checking the alignment.

## Issues

If you encounter any issues with running the code or have any questions, please create an [Issue](https://github.com/vaioic/pospisilik-lab-swiss-roll/issues) or send an email to opticalimaging@vai.org. If you are reporting a programmatic bug, please include any error messages to aid with troubleshooting.

## License

This project is licensed under the GPLv3 License. See the [LICENSE](LICENSE) file for details.

## Acknowledgements

### Contributors
<a href="https://github.com/vaioic/pospisilik-lab-swiss-roll/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=vaioic/pospisilik-lab-swiss-roll" />
</a>

### Dependencies

This project relies primarily on the following packages:

- ``oic-toolkit`` (image registration and display)
- scikit-image
- tifffile

**Note:** For the full dependency list, see [requirements.txt](requirements.txt).

## Changelog

### v0.1.0 (2026-06-14)
* Initial version with registration using log-polar phase correlation and TV-L1 optical flow
* Added export of the registered images as a stacked OME-TIFF
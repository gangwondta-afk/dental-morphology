# HAPC — Public Web Edition

Created by Sion Hwang.

HAPC provides VITA / CIELAB shade gradient planning, 3D model import and preview, sliced G-code inspection, layer simulation, and CSV plan export. GLB and USDZ copies can be saved on the visitor’s device. Imported model files are processed locally in the browser.

The public edition supports local GLB/USDZ export. Automatic cross-device AR QR transfer is not included.

## Website

This directory is designed for GitHub Pages under the existing dental-morphology site:

https://gangwondta-afk.github.io/dental-morphology/hapc/

GitHub Pages must publish the `main` branch from the repository root. This app needs no build, package installation, server, or API key. The images use relative URLs, so the app works from this subdirectory. Current browsers and internet access are needed to load the version-pinned 3D export and STEP import modules from jsDelivr.

JavaScript syntax, local asset paths and mocked GLB/USDZ download flows were checked. Browser conversion and physical AR behavior have not been tested for this release.

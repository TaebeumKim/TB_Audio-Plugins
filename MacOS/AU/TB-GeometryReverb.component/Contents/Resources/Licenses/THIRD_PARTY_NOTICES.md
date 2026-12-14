# Third-party notices

## JUCE

TB_GeometryReverb is built with JUCE 8.0.12. JUCE is supplied and used under the licence selected by the project owner. Consult the JUCE licence and privacy materials that accompany the installed SDK: <https://juce.com/legal/juce-8-licence/>.

No JUCE source is copied into this repository; the Projucer project references `C:/JUCE/modules`.

## Algorithm references

The publications and documentation listed in `PROCESSING_RESEARCH.md` are research references. No source code, measured impulse response, mesh, or other copyrighted asset from those references is redistributed here.

## ufbx

FBX import is provided by ufbx version 0.23.0, tag `v0.23.0`,
dereferenced commit `fcc5d6ba444cfd3eb80677dba5e37e493941abe5`.
The vendored files have the following SHA-256 hashes:

- `ufbx.c`: `7d8d6ae4373f71692f295ff49ee0826466306ebcaa80b0e587c13ed047b98cea`
- `ufbx.h`: `942481725372d2ac4da5e77a062b47c20054a3440e7ee09a6043f99fe1f130ed`
- `LICENSE`: `0dd48ebadf52273c736256325c8f078c03c8bb4facee22a4122de0ad3f615391`

ufbx offers a choice of MIT or public-domain terms. This project selects the
MIT License. The upstream dual-licence file is retained at
`Source/ThirdParty/ufbx/LICENSE`. ufbx is compiled into the product and requires no
runtime DLL.

Copyright (c) 2020 Samuli Raivio

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Optional acceleration libraries

No Assimp or Embree binary or source is included in version 0.1. OBJ parsing,
topology checks, ray/triangle tests, and acceleration structures are
project-owned implementations. If a third-party ray kernel is added later,
its exact version, licence text, binary obligations, and notices must be added
before release.

## Included model assets

`Models/Tetrahedron.obj`, `Models/Cube.obj`, `Models/Sphere.obj`,
`Models/CubeAscii.fbx`, and `Models/CubeBinary.fbx` were generated specifically
for this project and have no external attribution requirement. The sample meshes
may be redistributed under CC0-1.0; the plug-in source and branding remain under
the project owner's chosen licence.

The FBX fixtures contain the same project-owned two-metre cube in ASCII and
binary FBX 7400 form. Their SHA-256 hashes are:

- `CubeAscii.fbx`: `93cd1174ecd4fa90a22bd2e5d94a0596e3295dbb6d2ecc37cc53785cf26872c7`
- `CubeBinary.fbx`: `f94393ec2f1abb71f286dec19b25ff8ab8e617ec8d71c22c6e472bd5eeb05aad`

No third-party audio examples are bundled.

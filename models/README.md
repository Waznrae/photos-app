# Photo models

These run on the phone. No photo leaves it. Each file was converted to ONNX and shrunk to 8-bit numbers, except `face-find.onnx`, which is unchanged.

| File | What it does | Made from | Licence |
| --- | --- | --- | --- |
| `find-image.onnx`, `find-words.onnx` | Search by description | TinyCLIP ViT-40M-32-Text-19M, Copyright (c) Microsoft Corporation | MIT |
| `depth.onnx` | How near things are | MiDaS v2.1 small, Copyright (c) 2019 Intel ISL (Intel Intelligent Systems Lab) | MIT |
| `person.onnx` | Where people are | MediaPipe selfie multiclass, Copyright The MediaPipe Authors | Apache 2.0 |
| `touch.onnx` | The outline of what you tap | MediaPipe magic touch, Copyright The MediaPipe Authors | Apache 2.0 |
| `face-find.onnx` | Where faces are | YuNet, Copyright (c) 2022-2026, Shiqi Yu (ShiqiYu/libfacedetection.train) | BSD 3-Clause |
| `face-know.onnx` | Which faces look alike | SFace, from OpenCV Zoo | Apache 2.0 |

## MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Apache License 2.0

The MediaPipe models and SFace are used under the Apache License, Version 2.0: https://www.apache.org/licenses/LICENSE-2.0. They were changed by converting and shrinking them.

## BSD 3-Clause License (YuNet)

Copyright (c) 2022-2026, Shiqi Yu
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors
   may be used to endorse or promote products derived from this software
   without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

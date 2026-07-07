# Open Source Licenses

CogniCards is built with the help of the following third‑party open‑source software. We're grateful to their authors and communities. Each component is included under the terms of its respective license, reproduced below.

---

## Zstandard (zstd)

**Copyright © 2016‑present, Facebook, Inc. All rights reserved.**

Zstandard is a fast lossless compression library from Meta (Facebook). CogniCards bundles the single‑file Zstandard decompressor to **read and write compressed `.apkg` flashcard packages** during import and export, so decks exported from other flashcard apps in the newer compressed format can be opened. Zstandard is licensed under the **BSD 3‑Clause License**.

Project: https://github.com/facebook/zstd

```
BSD License

For Zstandard software

Copyright (c) 2016-present, Facebook, Inc. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

 * Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.

 * Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

 * Neither the name Facebook nor the names of its contributors may be used
   to endorse or promote products derived from this software without
   specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
```

---

## MathJax

**Copyright © 2009‑2024 The MathJax Consortium.**

MathJax renders mathematical notation. CogniCards bundles MathJax to **typeset math on flashcards** (for example, LaTeX‑style expressions). MathJax is licensed under the **Apache License, Version 2.0**.

Project: https://www.mathjax.org · Full license: https://www.apache.org/licenses/LICENSE-2.0

```
                                 Apache License
                           Version 2.0, January 2004
                        https://www.apache.org/licenses/

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       https://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions. "License" shall mean the terms and conditions for use,
      reproduction, and distribution as defined by Sections 1 through 9 of
      this document. "Licensor", "You", "Source", "Object", "Work",
      "Derivative Works", and "Contribution" have the meanings given in the
      full text of the License available at the URL above.

   2. Grant of Copyright License. Subject to the terms and conditions of this
      License, each Contributor grants to You a perpetual, worldwide,
      non-exclusive, no-charge, royalty-free, irrevocable copyright license to
      reproduce, prepare Derivative Works of, publicly display, publicly
      perform, sublicense, and distribute the Work and such Derivative Works
      in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of this
      License, each Contributor grants to You a perpetual, worldwide,
      non-exclusive, no-charge, royalty-free, irrevocable (except as stated in
      this section) patent license to make, have made, use, offer to sell,
      sell, import, and otherwise transfer the Work.

   4. Redistribution. You may reproduce and distribute copies of the Work or
      Derivative Works thereof in any medium, with or without modifications,
      provided that You meet the conditions of the License, including
      retaining this License, all copyright, patent, trademark, and
      attribution notices, and any NOTICE text.

   7. Disclaimer of Warranty. Unless required by applicable law or agreed to
      in writing, Licensor provides the Work on an "AS IS" BASIS, WITHOUT
      WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

   8. Limitation of Liability. In no event and under no legal theory shall any
      Contributor be liable to You for damages arising as a result of this
      License or out of the use or inability to use the Work.

   The complete, authoritative text of the Apache License, Version 2.0 is
   available at https://www.apache.org/licenses/LICENSE-2.0
```

---

_This list covers the third‑party code bundled in CogniCards. The rest of the app is built on Apple's frameworks (SwiftUI, SwiftData, CloudKit) under their standard terms._

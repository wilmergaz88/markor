# LaTeX/KaTeX Support Investigation Report

**Date**: 2026-01-18
**Branch**: `claude/investigate-latex-support-lY6p4`
**Status**: ✅ **LaTeX support is FULLY IMPLEMENTED and FUNCTIONAL**

---

## Executive Summary

Markor **already has full LaTeX/KaTeX support** implemented since version 1.2 (September 2018). The implementation is production-ready, well-integrated, and supports both inline and display mathematical expressions using the KaTeX rendering engine.

**Key Findings:**
- ✅ KaTeX is fully integrated with custom Flexmark parser extension
- ✅ Supports inline math (`$...$`) and display math (`$$...$$`)
- ✅ Includes chemistry notation support via mhchem
- ✅ User-configurable via Settings → Format → Markdown → Math
- ✅ Works in both light and dark themes
- ✅ Graceful error handling (invalid math doesn't crash preview)

---

## Current Implementation Details

### 1. Architecture Overview

```
User Markdown → Flexmark Parser (with KaTeX Extension)
                      ↓
              HTML with .katex classes
                      ↓
          WebView with KaTeX JavaScript
                      ↓
              Rendered Math Formulas
```

### 2. Key Components

#### Parser Layer
- **File**: `app/thirdparty/java/other/com/vladsch/flexmark/ext/katex/FlexmarkKatexExtension.java`
- **Purpose**: Custom Flexmark extension that parses LaTeX math syntax
- **Features**:
  - `KatexInlineMathParser` - Handles `$...$` syntax
  - `KatexDisplayMathParser` - Handles `$$...$$` syntax
  - `KatexNodeRenderer` - Generates HTML with `.katex` class

#### Converter Layer
- **File**: `app/src/main/java/net/gsantner/markor/format/markdown/MarkdownTextConverter.java`
- **Key Logic** (lines 272-279):
  ```java
  if (markup.contains("$")) {
      if (as.isMarkdownMathEnabled()) {
          head += HTML_KATEX_INCLUDE;  // Inject KaTeX libraries
          head += CSS_KATEX;           // Inject custom CSS
      } else {
          markup = markup.replace("$", "\\$");  // Escape $ when disabled
      }
  }
  ```
- **Optimization**: Only loads KaTeX assets when `$` is present in document

#### Rendering Layer
- **Files**: `app/thirdparty/assets/katex/`
  - `katex.min.js` (269 KB) - Core KaTeX rendering engine
  - `katex.min.css` (23 KB) - Styling and fonts
  - `auto-render.min.js` (3.4 KB) - Auto-detection helper
  - `mhchem.min.js` (33 KB) - Chemistry notation support
  - `katex-render.js` (461 bytes) - **Custom Markor integration script**

#### Custom Integration Script
**File**: `app/thirdparty/assets/katex/katex-render.js`
```javascript
(function () {
    document.addEventListener("DOMContentLoaded", function () {
        var mathElems = document.getElementsByClassName("katex");
        var elems = [];
        for (const i in mathElems) {
            if (mathElems.hasOwnProperty(i)) elems.push(mathElems[i]);
        }

        elems.forEach(elem => {
            katex.render(elem.textContent, elem, {
                throwOnError: false,                    // Graceful error handling
                displayMode: elem.nodeName !== 'SPAN'   // Auto-detect inline vs block
            });
        });
    });
})();
```

### 3. Supported Syntax

#### Inline Math
```markdown
The equation $ E = mc^2 $ is Einstein's famous formula.
```
Renders as: The equation <span class="katex">E = mc^2</span> (inline)

#### Display Math (Block)
```markdown
$$
\begin{array}{c}
\nabla \times \vec{\mathbf{B}} = \frac{4\pi}{c}\vec{\mathbf{j}}
\end{array}
$$
```
Renders as centered block-level equation

#### Chemistry (mhchem)
```markdown
$ \ce{H2O} $ or $ \ce{CO2 + H2O -> H2CO3} $
```

### 4. User Configuration

**Settings Path**: Settings → Format → Markdown → Math

**Preference Details**:
- **Key**: `pref_key__markdown_render_math`
- **Type**: CheckBox
- **Default**: `false` (disabled by default)
- **XML**: `app/src/main/res/xml/preferences_master.xml` (line 481)
- **Java**: `app/src/main/java/net/gsantner/markor/model/AppSettings.java` (line 222)

**Behavior**:
- **When enabled**: Full KaTeX rendering with all features
- **When disabled**: Dollar signs are escaped (`$` → `\$`) to prevent issues

---

## Features & Capabilities

### ✅ What Works Well

1. **Full KaTeX Reference Support**
   - All functions listed at https://katex.org/docs/supported.html
   - Greek letters, operators, symbols, arrows, relations
   - Matrices, arrays, tables
   - Fractions, roots, calculus notation
   - Accents, decorations, spacing

2. **Chemistry Notation**
   - Chemical formulas: `\ce{H2O}`
   - Chemical equations: `\ce{A + B -> C}`
   - Reaction arrows and states

3. **Theme Integration**
   - Works in both light and dark modes
   - Font sizes inherit from document settings
   - CSS: `.katex { font-size: inherit; }`

4. **Performance Optimizations**
   - Conditional loading: Only loads KaTeX when `$` is present
   - Efficient parsing: Uses regex patterns for math detection
   - Non-blocking rendering: `throwOnError: false`

5. **Error Handling**
   - Invalid LaTeX doesn't crash the preview
   - Shows raw text when rendering fails
   - User can fix and re-render

### 📚 Documentation

**User Reference File**: `samples/markor-markdown-reference.md` (lines 103-116)
- Explains how to enable math rendering
- Shows inline and block examples
- Links to official KaTeX documentation
- Mentioned in README.md FAQ section

**README.md FAQ** (lines 243-247):
> #### Can I use Markor in class to write down equations? (Math)
> Yes, Markor has advanced functionalities for math! Enable the feature by checking Settings»Format»Markdown»Math.

---

## Version History & Improvements

### Initial Implementation
- **v1.2** (September 2018) - Initial KaTeX integration
  - Inline math (`$...$`)
  - Display math (`$$...$$`)
  - User setting to enable/disable

### Major Improvements
- **v1.6** (December 2018) - Improved inline math handling
- **v2.8** (October 2021) - Multiple enhancements:
  - Better `\\` line breaks usage (#1196)
  - Improved/Fixed KaTeX integration (#1576, #1389, #1393)
  - Added mhchem chemistry support (#1575)
- **v2.9** (January 2022) - Better math support with mhchem

### Recent Status
- **v2.10+** - Maintained and stable
- No open critical issues with math rendering

---

## Potential Enhancements

While the current implementation is fully functional, here are potential improvements for consideration:

### 1. **Additional Delimiters** (Low Priority)
- **Current**: `$...$` and `$$...$$`
- **Could Add**: `\(...\)` and `\[...\]` (LaTeX standard)
- **Benefit**: More portable between different Markdown renderers
- **Effort**: Modify `FlexmarkKatexExtension.java` regex patterns
- **Risk**: Low, but requires thorough testing

### 2. **KaTeX Version Update** (Medium Priority)
- **Current**: Unknown version (likely 0.11.x - 0.13.x based on file sizes)
- **Latest**: KaTeX 0.16.x (as of 2024)
- **Benefits**:
  - New functions and symbols
  - Performance improvements
  - Bug fixes
- **Effort**: Replace asset files, test compatibility
- **Files to Update**:
  ```
  app/thirdparty/assets/katex/katex.min.js
  app/thirdparty/assets/katex/katex.min.css
  app/thirdparty/assets/katex/auto-render.min.js
  app/thirdparty/assets/katex/mhchem.min.js
  app/thirdparty/assets/katex/fonts/*
  ```

### 3. **Copy Extension** (Low Priority)
- **Feature**: Allow users to copy rendered math as LaTeX source
- **Implementation**: Add KaTeX copy extension
- **File**: `app/thirdparty/assets/katex/copy-tex.min.js`
- **Benefit**: Easier to reuse math expressions

### 4. **Math in Edit Mode** (Low Priority, Complex)
- **Current**: Math only visible in preview mode
- **Could Add**: Real-time inline preview of math while editing
- **Benefit**: Better WYSIWYG experience
- **Effort**: High - would require significant editor changes
- **Risk**: Performance concerns on complex documents

### 5. **Default Setting** (Low Priority, Controversial)
- **Current**: Math rendering disabled by default
- **Could Change**: Enable by default for new users
- **Benefit**: Users discover feature more easily
- **Risk**: Unexpected rendering for users who use `$` for currency
- **Alternative**: First-run wizard or tooltip

### 6. **Custom Macros** (Medium Priority)
- **Feature**: Allow users to define LaTeX macros
- **Example**: `\newcommand{\R}{\mathbb{R}}`
- **Implementation**: Add macro configuration in settings
- **Benefit**: Shorter, more readable math expressions
- **Effort**: Moderate - requires settings UI and KaTeX configuration

### 7. **Performance Profiling** (Low Priority)
- **Action**: Measure rendering time on documents with many equations
- **Benefit**: Identify optimization opportunities
- **Tools**: Android Profiler, Chrome DevTools

### 8. **Accessibility** (Medium Priority)
- **Current**: KaTeX generates MathML for screen readers (when enabled)
- **Could Add**: Explicit MathML output option
- **Implementation**: Set KaTeX option `output: "mathml"`
- **Benefit**: Better support for visually impaired users

---

## Known Limitations

### 1. **Parser Limitations**
- **Single-line focused**: Multi-line equations need explicit `$$...$$`
- **Dollar sign escaping**: When math is disabled, must escape `$` manually
- **No mixed delimiters**: Can't mix `$` and `\(` in same document

### 2. **KaTeX vs Full LaTeX**
- **Not supported**:
  - TikZ diagrams (graphics)
  - BibTeX/citations
  - Custom packages beyond KaTeX core
  - Some advanced LaTeX commands
- **Alternative**: Use KaTeX-supported subset only
- **Reference**: https://katex.org/docs/supported.html

### 3. **Mobile-Specific**
- **Font size**: Very small on some devices (inherits from theme)
- **Touch interaction**: Can't zoom into complex equations easily
- **Copy-paste**: Can't easily copy rendered math (only source)

### 4. **Performance**
- **Large documents**: Many equations may slow preview rendering
- **Mitigation**: Current optimization (conditional loading) helps
- **Future**: Consider lazy loading or viewport-based rendering

---

## Testing Recommendations

If any changes are made to math rendering, test the following:

### Test Cases

1. **Basic Syntax**
   ```markdown
   $ x^2 + y^2 = z^2 $
   $$\frac{a}{b}$$
   ```

2. **Complex Equations**
   ```markdown
   $$\begin{pmatrix}
   a & b \\
   c & d
   \end{pmatrix}$$
   ```

3. **Chemistry**
   ```markdown
   $ \ce{H2SO4 -> H+ + HSO4-} $
   ```

4. **Edge Cases**
   - Empty math: `$ $` and `$$$$`
   - Nested dollars: `$a $ b$ c$`
   - Escaped dollars: `\$not math\$`
   - Long equations spanning multiple paragraphs
   - Math in lists, tables, blockquotes

5. **Error Handling**
   - Invalid syntax: `$ \invalid $`
   - Unclosed delimiters: `$ x^2`
   - Special characters: `$ & % # $`

6. **Theme Compatibility**
   - Light theme rendering
   - Dark theme rendering
   - Custom fonts
   - Large/small text sizes

7. **Performance**
   - Document with 100+ equations
   - Very long equations (>1000 chars)
   - Rapid preview switching

---

## Conclusion

**LaTeX support in Markor is complete and production-ready.** The implementation using KaTeX is:
- ✅ Fully functional
- ✅ Well-integrated with the Flexmark parser
- ✅ Performant with smart optimizations
- ✅ User-configurable
- ✅ Well-documented for users

**No immediate action is required.** The feature works as designed and meets the needs of users who want to write mathematical content in Markdown.

**Optional improvements** listed above could enhance the feature further, but none are critical. The most valuable enhancement would likely be updating to the latest KaTeX version to get bug fixes and new features.

---

## References

### Internal Files
- Parser: `app/thirdparty/java/other/com/vladsch/flexmark/ext/katex/FlexmarkKatexExtension.java`
- Converter: `app/src/main/java/net/gsantner/markor/format/markdown/MarkdownTextConverter.java`
- Assets: `app/thirdparty/assets/katex/`
- Settings: `app/src/main/res/xml/preferences_master.xml` (line 481)
- Sample: `samples/markor-markdown-reference.md` (lines 103-116)

### External Resources
- KaTeX Homepage: https://katex.org/
- Supported Functions: https://katex.org/docs/supported.html
- Support Table: https://katex.org/docs/support_table.html
- GitHub Repo: https://github.com/KaTeX/KaTeX

### Changelog References
- NEWS.md: v1.2 (line 1516), v1.6 (line 1349), v2.8 (lines 300, 308)
- README.md: FAQ section (lines 243-247)

---

**Report prepared by**: Claude (AI Assistant)
**Repository**: https://github.com/gsantner/markor
**License**: Project follows Apache 2.0 and MIT licenses

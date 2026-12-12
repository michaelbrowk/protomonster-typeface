# Protomonster 1.303

12 December 2026

Protomonster 1.303 improves spacing and combining marks in Latin and Cyrillic. It keeps the 400–700 weight axis, Medium 500 default and 430 glyphs.

- Fixed mark placement on both M alternates with eyes in `ss01`.
- Added 372 contextual spacing rules for adjacent accents on i, j and Cyrillic і.
- Adjusted sidebearings on ł, đ, Ї, ї, Ī, ī, Ï, ï, Î and î. Preserved the 1.302 spacing corrections for accented pairs and punctuation after Cyrillic т. Matched Cyrillic ОТ to Latin OT.
- Opened the gap between the two stems of ¶ in heavier weights and fixed a contour rounding issue in ¼.

Release checks covered all 301 integer weights, 1,170,911 pair and weight combinations across seven weights, and 9,072 adjacent accent combinations. All eleven font exports rebuilt byte for byte.

---

# Protomonster 1.302

6 November 2026. Local spacing fixes following the typography audit.

- Separated neighboring accents in the expanded Latin and Cyrillic character set, including Ukrainian її and Latvian Tīrs, Vīns and sirdī.
- Opened the tight Cyrillic ОТ pair and moved the comma and period closer to Cyrillic т.
- Preserved all 430 glyph outlines, individual advance widths, character coverage, vertical metrics and the existing marker character.

Variable 400–700, default Medium 500; Regular, Medium and Bold.

Verification of the final 1.302 build covers 472 changed pairs at 301 weights (142,072 geometry checks), 187,222 normalization checks, and 46,985 letter pairs in each of three masters with no intersections. All 11 exports rebuild byte-identically. All 430 outlines and individual widths remain unchanged. Native CoreText proofs cover 32/64/128 px and seven variable weights; craft-owner and independent review results are included with the sources. These are bounded checks, not a claim about every application or arbitrary text.

The download contains 11 font files and the unchanged LICENSE.txt. Preview images, CSS and the local interactive specimen are available in the repository.

---

# Protomonster 1.301

23 October 2026. Refined lowercase r and its accented forms ŕ and ř.

- Lighter shoulder, continuous inner stem-to-shoulder transition and cleaner terminal.
- Preserved marker character, outer silhouette, advance widths, kerning and accents.
- The remaining 427 glyphs, coverage, vertical metrics and OpenType layout are unchanged from 1.300.

Three different agents reviewed every affected glyph across seven weights and 32/64/128 px word proofs. The accepted drawing was preserved exactly in this versioned build. Local verification covered all 301 integer weights, 17,199 shaped pair comparisons, normalization and 11 byte-identical rebuilds. These are bounded checks, not a guarantee for every application or text.

Free personal and commercial use under the included Protomonster Free Font License; redistribution of modified font files requires separate permission. The download contains only 11 font files plus LICENSE.txt.

---

# Protomonster 1.300

22 October 2026. Character-set expansion and marker arrow redesign, incorporating the improved vertical metrics from local 1.205.

- 430 glyphs and 427 Unicode mappings: 169 new glyphs / 168 new encoded characters compared with 1.204.
- Extended European Latin: additional accented letters, Œœ, Ÿ, ẞ, Ðð, Þþ, Ĳĳ and others.
- Ukrainian and Belarusian letters Ґґ Єє Іі Її Ўў, plus modifier-letter apostrophe ʼ.
- Currency and punctuation: £ ¥ ¢ ¡ ¿ ‰ ‹ › ‚ ′ ″ ‑ ¶.
- Nine original marker-style arrows; ≠ ≤ ≥ ≈ ∞ √; nine fractions and fraction slash; superscript and subscript digits 0–9.
- Eight combining marks, mark positioning and contextual dotless į for decomposed accents.
- Vertical metrics align text more naturally in line boxes; outlines of pre-existing letters remain as in the accepted 1.204 drawing.

Variable 400–700, default Medium 500; static Regular 400 / Medium 500 / Bold 700. True lowercase, ordinary M/М and optional eyes through ss01 are retained.

Each new glyph received three independent agent reviews across five weights. The nine redrawn arrows received a separate three-reviewer pass. Release checks verify preservation of the accepted outlines and layout data, dense weight interpolation, normalization and reproducibility. These checks cover display use and the recorded proofs, not every possible language, word or application. Earlier releases remain available in Git history and GitHub Releases.

---

# Protomonster 1.204

Обновление от 21 октября 2026, включает локальные доработки 1.201–1.204.

- Д/д: цельное нижнее левое соединение без двойной ступеньки.
- O/О, Q/Ø и акцентированные O: увеличена высота, сохранена толщина крайних штрихов; согласованы акценты и 28 кернинговых пар.
- Доведены r, m, E/Е и родственные формы, просветы ф, стыки б и И/Й/и/й.
- Исправлены локальные зубцы и соединения в ряде прописных, u/y/у и их акцентированных вариантах; раскрыты тесные участки € и § в Bold.
- Уточнены 0/6/8/9, центр Ж/ж; строчная l получила отличимый выход и стала шире на 45 единиц на 1000 UPM.

Сохранены наклон, маркерные окончания, истинные строчные, default Medium 500, диапазон 400–700 и вариант M/М с глазами через ss01. Текущая y оставлена без дополнительного сглаживания хвоста.

Полный визуальный просмотр охватил 261 глиф × 3 начертания. После последнего прохода повторно просмотрены изменённые формы и слова в шести весах. Финальные проверки 1.204: 301 вес × 46 изменённых глифов, 144578 парных контекстов и 5040 контекстов с диакритикой без новых пересечений; 11/11 побайтово воспроизводимых экспортов.

Известное ограничение: острые внутренние V у № в Bold сохранены. Экспериментальное сглаживание не вошло в релиз из-за дефектов интерполяции. Проверки ориентированы на короткий display-текст от 32 px и не означают тестирование всех приложений или отсутствие всех унаследованных тесных пар.

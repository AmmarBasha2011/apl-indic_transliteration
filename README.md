# مكتبة indic_transliteration للغة APL

مكتبة indic_transliteration للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `indic_transliteration`.

## التثبيت

```
عمار مكتبة تحميل indic_transliteration
```

أو من داخل مشروعك:

```apl
استورد indic_transliteration
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `indic_transliteration`، فلازم تكون متسطبة:

```
pip install indic_transliteration
```

## الكلمات اللي بتضيفها

**228 عنصراً عربياً** (الدوال: 135، الثوابت: 93).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ينديك_ترانسليتيراتيون_تاميل_تولس_سوفتين` | `indic_transliteration.tamil_tools.soften` | دالة |
| `ينديك_ترانسليتيراتيون_تاميل_تولس_ضبط_تاميل_سوفت_كونسونانتس` | `indic_transliteration.tamil_tools.set_tamil_soft_consonants` | دالة |
| `ينديك_ترانسليتيراتيون_تاميل_تولس_فيكس_نيف_تا_ترانسليتيراتيونس` | `indic_transliteration.tamil_tools.fix_naive_ta_transliterations` | دالة |
| `ينديك_ترانسليتيراتيون_تاميل_تولس_هاردين` | `indic_transliteration.tamil_tools.harden` | دالة |
| `ينديك_ترانسليتيراتيون_تشارت_ماكير_جلب_سكريبت_طبّق` | `indic_transliteration.chart_maker.get_script_map` | دالة |
| `ينديك_ترانسليتيراتيون_تشارت_ماكير_فرّغ_سكريبت_طبّق` | `indic_transliteration.chart_maker.dump_script_map` | دالة |
| `ينديك_ترانسليتيراتيون_ديتيكت_ديتيكت` | `indic_transliteration.detect.detect` | دالة |
| `ينديك_ترانسليتيراتيون_ديتيكت_ريجيكس` | `indic_transliteration.detect.Regex` | دالة |
| `ينديك_ترانسليتيراتيون_ديتيكت_ليكيلي_درافيديان` | `indic_transliteration.detect.likely_dravidian` | دالة |
| `ينديك_ترانسليتيراتيون_ديدوبليكاتيون_جلب_ابروكس_ديدوبليكاتينج_مفتاح` | `indic_transliteration.deduplication.get_approx_deduplicating_key` | دالة |
| `ينديك_ترانسليتيراتيون_رومان_نوميرالس_احذف_شورتينينجس` | `indic_transliteration.roman_numerals.remove_shortenings` | دالة |
| `ينديك_ترانسليتيراتيون_رومان_نوميرالس_اسي_إلى_رومان` | `indic_transliteration.roman_numerals.ascii_to_roman` | دالة |
| `ينديك_ترانسليتيراتيون_رومان_نوميرالس_رومان_إلى_اسي` | `indic_transliteration.roman_numerals.roman_to_ascii` | دالة |
| `ينديك_ترانسليتيراتيون_رومان_نوميرالس_كونفيرت_إلى_نوميرال` | `indic_transliteration.roman_numerals.convert_to_numeral` | دالة |
| `ينديك_ترانسليتيراتيون_رومان_نوميرالس_كونفيرت_إلى_ينتيجير` | `indic_transliteration.roman_numerals.convert_to_integer` | دالة |
| `ينديك_ترانسليتيراتيون_رومان_نوميرالس_وس_شورتينينجس` | `indic_transliteration.roman_numerals.use_shortenings` | دالة |
| `ينديك_ترانسليتيراتيون_ساكريد_تيكستس_ستشيم_ديكود_نونيتاليسيزيد` | `indic_transliteration.sacred_texts_scheme.decode_nonitalicized` | دالة |
| `ينديك_ترانسليتيراتيون_ساكريد_تيكستس_ستشيم_ديكود_يتاليسيزيد_نص` | `indic_transliteration.sacred_texts_scheme.decode_italicized_text` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ترانسليتيرات` | `indic_transliteration.sanscript.transliterate` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_جلب_رقم` | `indic_transliteration.sanscript.get_number` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_جلب_ستاندارد_فورم` | `indic_transliteration.sanscript.get_standard_form` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيم_طبّق` | `indic_transliteration.sanscript.SchemeMap` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_اكسينت_أضف_اكسينت_إلى_بريفياوس_سيلابل` | `indic_transliteration.sanscript.schemes.brahmic.accent.add_accent_to_previous_syllable` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_اكسينت_أضف_اكسينت_إلى_نهاية` | `indic_transliteration.sanscript.schemes.brahmic.accent.add_accent_to_end` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_اكسينت_أضف_ديبيندينت_اكسينتس` | `indic_transliteration.sanscript.schemes.brahmic.accent.add_dependent_accents` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_اكسينت_إلى_US_اكسينتس` | `indic_transliteration.sanscript.schemes.brahmic.accent.to_US_accents` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_اكسينت_إلى_شاتاباثا_سفارا` | `indic_transliteration.sanscript.schemes.brahmic.accent.to_shatapatha_svara` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_اكسينت_ديتيكت_فاك_US_اكسينتس` | `indic_transliteration.sanscript.schemes.brahmic.accent.detect_fake_US_accents` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_اكسينت_ستريب_اكسينتس` | `indic_transliteration.sanscript.schemes.brahmic.accent.strip_accents` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_اكسينت_ضبط_ديرغا_سفاريتاس` | `indic_transliteration.sanscript.schemes.brahmic.accent.set_diirgha_svaritas` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_اكسينت_فروم_US_إلى_ك_A_ثاكا_نوتاتيون` | `indic_transliteration.sanscript.schemes.brahmic.accent.from_US_to_kAThaka_notation` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_اكسينت_فيكس_ك_A_ثاكا_نوتاتيون` | `indic_transliteration.sanscript.schemes.brahmic.accent.fix_kAThaka_notation` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم_ابلي_رومان_نوميرالس` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme.apply_roman_numerals` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم_احذف_بونكتواتيون` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme.remove_punctuation` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم_احذف_سفاراس` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme.remove_svaras` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم_احذف_نوميرالس` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme.remove_numerals` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم_اربط_بوست_فيراما` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme.join_post_viraama` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم_اربط_سترينجس` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme.join_strings` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم_جلب_ادجاسينت_سيلابل_فهرس` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme.get_adjacent_syllable_index` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم_جلب_كونسونانت_ليتيرس` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme.get_consonant_letters` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم_جلب_ليتيرس` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme.get_letters` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم_جلب_نوميرالس` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme.get_numerals` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم_دو_فيانجانا_سفارا_اربط` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme.do_vyanjana_svara_join` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم_دوت_فور_نوميريك_يدس` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme.dot_for_numeric_ids` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم_ساندهي_سانسكريت` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme.sandhi_sanskrit` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم_قسّم_فيانجاناس_اند_سفاراس` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme.split_vyanjanas_and_svaras` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_بينجالي_ستشيم` | `indic_transliteration.sanscript.schemes.brahmic.BengaliScheme` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_بينجالي_ستشيم_ريبلاك_خاندا` | `indic_transliteration.sanscript.schemes.brahmic.BengaliScheme.replace_khanda` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_تاميل_ستشيم` | `indic_transliteration.sanscript.schemes.brahmic.TamilScheme` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_تاميل_ستشيم_ترانسليتيرات_سوبسكريبتيد` | `indic_transliteration.sanscript.schemes.brahmic.TamilScheme.transliterate_subscripted` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_تاميل_ستشيم_ترانسليتيرات_سوبيركريبتيد` | `indic_transliteration.sanscript.schemes.brahmic.TamilScheme.transliterate_supercripted` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_تاميل_ستشيم_موف_بعد_فيراما_سوبسكريبتس` | `indic_transliteration.sanscript.schemes.brahmic.TamilScheme.move_after_virama_subscripts` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_تاميل_ستشيم_موف_بعد_فيراما_سوبيرسكريبتس` | `indic_transliteration.sanscript.schemes.brahmic.TamilScheme.move_after_virama_superscripts` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_تاميل_ستشيم_موف_قبل_ماترا_سوبسكريبتس` | `indic_transliteration.sanscript.schemes.brahmic.TamilScheme.move_before_maatraa_subscripts` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_تاميل_ستشيم_موف_قبل_ماترا_سوبيرسكريبتس` | `indic_transliteration.sanscript.schemes.brahmic.TamilScheme.move_before_maatraa_superscripts` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_تيلوجو_ستشيم` | `indic_transliteration.sanscript.schemes.brahmic.TeluguScheme` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_تيلوجو_ستشيم_ريبلاك_ن` | `indic_transliteration.sanscript.schemes.brahmic.TeluguScheme.replace_n` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_جورموخي_ستشيم` | `indic_transliteration.sanscript.schemes.brahmic.GurmukhiScheme` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_جورموخي_ستشيم_ريبلاك_اداك` | `indic_transliteration.sanscript.schemes.brahmic.GurmukhiScheme.replace_addak` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_ريدو_وبابادا_ساندهيس` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.redo_upapada_sandhis` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_فورك_كسول_انوسفارا` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.force_lazy_anusvaara` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_فيكس_كسول_انوسفارا` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.fix_lazy_anusvaara` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_فيكس_كسول_فيسارجا` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.fix_lazy_visarga` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_فيكس_نومبيريد_فارجيا_فيانجاناس` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.fix_numbered_vargiiya_vyanjanas` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_كانادا_ستشيم` | `indic_transliteration.sanscript.schemes.brahmic.KannadaScheme` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_كانادا_ستشيم_ريبلاك_ن` | `indic_transliteration.sanscript.schemes.brahmic.KannadaScheme.replace_n` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_حمّل_ستشيم` | `indic_transliteration.sanscript.schemes.load_scheme` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_رومان_ستشيم` | `indic_transliteration.sanscript.schemes.roman.RomanScheme` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_رومان_ستشيم_جلب_داوبل_ليتيريد` | `indic_transliteration.sanscript.schemes.roman.RomanScheme.get_double_lettered` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_رومان_ستشيم_جلب_ستاندارد_فورم` | `indic_transliteration.sanscript.schemes.roman.RomanScheme.get_standard_form` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_رومان_ستشيم_مارك_وف_نون_ينديك_ين_سطر` | `indic_transliteration.sanscript.schemes.roman.RomanScheme.mark_off_non_indic_in_line` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_كابيتاليزابل_ستشيم` | `indic_transliteration.sanscript.schemes.roman.CapitalizableScheme` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_كابيتاليزابل_ستشيم_جلب_ستاندارد_فورم` | `indic_transliteration.sanscript.schemes.roman.CapitalizableScheme.get_standard_form` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_وبتيترانس_ستشيم` | `indic_transliteration.sanscript.schemes.roman.OptitransScheme` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_وبتيترانس_ستشيم_إلى_لي_ينديان` | `indic_transliteration.sanscript.schemes.roman.OptitransScheme.to_lay_indian` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_وبتيترانس_ستشيم_ابروكسيمات_فروم_يسو_وردو` | `indic_transliteration.sanscript.schemes.roman.OptitransScheme.approximate_from_iso_urdu` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_يترانس_ستشيم` | `indic_transliteration.sanscript.schemes.roman.ItransScheme` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_يترانس_ستشيم_فيكس_كسول_انوسفارا` | `indic_transliteration.sanscript.schemes.roman.ItransScheme.fix_lazy_anusvaara` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_ستشيم` | `indic_transliteration.sanscript.schemes.Scheme` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_ستشيم_ابروكسيمات_فيسارجاس` | `indic_transliteration.sanscript.schemes.Scheme.approximate_visargas` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_ستشيم_ابلي_شورتكوتس` | `indic_transliteration.sanscript.schemes.Scheme.apply_shortcuts` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_ستشيم_ريبلاك_تيرمينال_انوسفارا` | `indic_transliteration.sanscript.schemes.Scheme.replace_terminal_anusvaara` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_ستشيم_فروم_ديفاناجاري` | `indic_transliteration.sanscript.schemes.Scheme.from_devanagari` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_ستشيم_فورك_كسول_انوسفارا` | `indic_transliteration.sanscript.schemes.Scheme.force_lazy_anusvaara` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_ستشيم_فيكس_كسول_انوسفارا` | `indic_transliteration.sanscript.schemes.Scheme.fix_lazy_anusvaara` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_ستشيم_فيكس_كسول_انوسفارا_يكسيبت_بادانتاس` | `indic_transliteration.sanscript.schemes.Scheme.fix_lazy_anusvaara_except_padaantas` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_ستشيم_فيكس_وم` | `indic_transliteration.sanscript.schemes.Scheme.fix_om` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_ستشيم_ونابلي_شورتكوتس` | `indic_transliteration.sanscript.schemes.Scheme.unapply_shortcuts` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_فيسارجا_ابروكسيماتيون` | `indic_transliteration.sanscript.schemes.VisargaApproximation` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_ميجراتور_ميجرات` | `indic_transliteration.sanscript.schemes.migrator.migrate` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_كلي_تيبير_وبتس_تشيك_ستشيم` | `indic_transliteration.sanscript_cli.typer_opts.check_scheme` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_كلي_تيبير_وبتس_كومبليت_ستشيم_اسم` | `indic_transliteration.sanscript_cli.typer_opts.complete_scheme_name` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_كلي_مين` | `indic_transliteration.sanscript_cli.main` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_كلي_وتيلس_اكتب_اوتبوت` | `indic_transliteration.sanscript_cli.utils.write_output` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_كلي_وتيلس_جلب_ينبوت_بيانات` | `indic_transliteration.sanscript_cli.utils.get_input_data` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_كلي_وتيلس_شو_خطأ` | `indic_transliteration.sanscript_cli.utils.show_error` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_كلي_وتيلس_شو_سوكسيس` | `indic_transliteration.sanscript_cli.utils.show_success` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_كلي_وتيلس_شو_معلومات` | `indic_transliteration.sanscript_cli.utils.show_info` | دالة |
| `ينديك_ترانسليتيراتيون_سانسكريبت_كلي_وتيلس_شو_وارنينج` | `indic_transliteration.sanscript_cli.utils.show_warning` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_جاوديا_إلى_ياست` | `indic_transliteration.font_converter.gaudiya.to_iast` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_سانسكريت_99_ديكود_سانسكريت_99` | `indic_transliteration.font_converter.sanskrit99.decode_sanskrit99` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_سانسكريت_99_سانسكريت_98_كونفيرتير` | `indic_transliteration.font_converter.sanskrit99.Sanskrit98Converter` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_سانسكريت_99_سانسكريت_99_كونفيرتير` | `indic_transliteration.font_converter.sanskrit99.Sanskrit99Converter` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_سانسكريت_99_سانسكريت_99_كونفيرتير_كونفيرت` | `indic_transliteration.font_converter.sanskrit99.Sanskrit99Converter.convert` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_شوشا_ديكود_شوشا` | `indic_transliteration.font_converter.shusha.decode_shusha` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_شوشا_شوشا_كونفيرتير` | `indic_transliteration.font_converter.shusha.ShushaConverter` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_شوشا_شوشا_كونفيرتير_كونفيرت` | `indic_transliteration.font_converter.shusha.ShushaConverter.convert` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_فيلثويس_دفنج_ديكود_فيلثويس_دفنج_جليف_اسم` | `indic_transliteration.font_converter.velthuis_dvng.decode_velthuis_dvng_glyph_name` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_فيلثويس_دفنج_ديكود_فيلثويس_دفنج_جليف_ناميس` | `indic_transliteration.font_converter.velthuis_dvng.decode_velthuis_dvng_glyph_names` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_فيلثويس_دفنج_فيناليز_فيلثويس_دفنج_نص` | `indic_transliteration.font_converter.velthuis_dvng.finalize_velthuis_dvng_text` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_كونفيرتير` | `indic_transliteration.font_converter.Converter` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_كونفيرتير_كونفيرت` | `indic_transliteration.font_converter.Converter.convert` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_كونفيرتير_كونفيرت_ميكسيد` | `indic_transliteration.font_converter.Converter.convert_mixed` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_هل_اسي` | `indic_transliteration.font_converter.is_ascii` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_وبينتيب_ديفاناجاري_افتح_نوع_ديفاناجاري_كونفيرتير` | `indic_transliteration.font_converter.opentype_devanagari.OpenTypeDevanagariConverter` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_وبينتيب_ديفاناجاري_افتح_نوع_ديفاناجاري_كونفيرتير_كونفيرت` | `indic_transliteration.font_converter.opentype_devanagari.OpenTypeDevanagariConverter.convert` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_وبينتيب_ديفاناجاري_بويلد_وبينتيب_ديفاناجاري_بوا_طبّق` | `indic_transliteration.font_converter.opentype_devanagari.build_opentype_devanagari_pua_map` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_وبينتيب_ديفاناجاري_بويلد_وبينتيب_ديفاناجاري_جليف_طبّق` | `indic_transliteration.font_converter.opentype_devanagari.build_opentype_devanagari_glyph_map` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_وبينتيب_ديفاناجاري_بويلد_وبينتيب_ديفاناجاري_جيد_طبّق` | `indic_transliteration.font_converter.opentype_devanagari.build_opentype_devanagari_gid_map` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_وبينتيب_ديفاناجاري_ديكود_اريال_ونيكود_ديفاناجاري` | `indic_transliteration.font_converter.opentype_devanagari.decode_arial_unicode_devanagari` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_وبينتيب_ديفاناجاري_ديكود_ديفاناجاري_فيسوال` | `indic_transliteration.font_converter.opentype_devanagari.decode_devanagari_visual` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_وبينتيب_ديفاناجاري_ستريب_سوبسيت_بريفيكس` | `indic_transliteration.font_converter.opentype_devanagari.strip_subset_prefix` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_وبينتيب_ديفاناجاري_فلاتينيد_جليف_سيجناتور` | `indic_transliteration.font_converter.opentype_devanagari.flattened_glyf_signature` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_وبينتيب_ديفاناجاري_نورماليز_فونت_فاميلي` | `indic_transliteration.font_converter.opentype_devanagari.normalize_font_family` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_ياست_ليجاسي_بالارام_كونفيرتير` | `indic_transliteration.font_converter.iast_legacy.BalaramConverter` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_ياست_ليجاسي_بالارام_كونفيرتير_كونفيرت` | `indic_transliteration.font_converter.iast_legacy.BalaramConverter.convert` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_ياست_ليجاسي_ترانس_ينديك_كونفيرتير` | `indic_transliteration.font_converter.iast_legacy.TransIndicConverter` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_ياست_ليجاسي_ترانس_ينديك_كونفيرتير_كونفيرت` | `indic_transliteration.font_converter.iast_legacy.TransIndicConverter.convert` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_ياست_ليجاسي_ديكود_بالارام_ياست` | `indic_transliteration.font_converter.iast_legacy.decode_balaram_iast` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_ياست_ليجاسي_ديكود_ترانسينديك_كومبينينج` | `indic_transliteration.font_converter.iast_legacy.decode_transindic_combining` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_ياست_ليجاسي_ديكود_لاتيكس_ياست` | `indic_transliteration.font_converter.iast_legacy.decode_latex_iast` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_ياست_ليجاسي_ديكود_وروبالاديوسكت` | `indic_transliteration.font_converter.iast_legacy.decode_urwpalladioskt` | دالة |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_ياست_ليجاسي_ديكود_يندولوجيست_جليف_اسم` | `indic_transliteration.font_converter.iast_legacy.decode_indologist_glyph_name` | دالة |
| `ينديك_ترانسليتيراتيون_ديتيكت_براهميك_FIRST_CODE_POINT` | `indic_transliteration.detect.BRAHMIC_FIRST_CODE_POINT` | ثابت |
| `ينديك_ترانسليتيراتيون_ديتيكت_براهميك_LAST_CODE_POINT` | `indic_transliteration.detect.BRAHMIC_LAST_CODE_POINT` | ثابت |
| `ينديك_ترانسليتيراتيون_رومان_نوميرالس_MODE_ASCII` | `indic_transliteration.roman_numerals.MODE_ASCII` | ثابت |
| `ينديك_ترانسليتيراتيون_رومان_نوميرالس_MODE_ستاندارد` | `indic_transliteration.roman_numerals.MODE_STANDARD` | ثابت |
| `ينديك_ترانسليتيراتيون_رومان_نوميرالس_MODE_لويركاس` | `indic_transliteration.roman_numerals.MODE_LOWERCASE` | ثابت |
| `ينديك_ترانسليتيراتيون_رومان_نوميرالس_ستاندارد_TRANS` | `indic_transliteration.roman_numerals.STANDARD_TRANS` | ثابت |
| `ينديك_ترانسليتيراتيون_رومان_نوميرالس_فيربوس` | `indic_transliteration.roman_numerals.VERBOSE` | ثابت |
| `ينديك_ترانسليتيراتيون_رومان_نوميرالس_لويركاس_TRANS` | `indic_transliteration.roman_numerals.LOWERCASE_TRANS` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_HK` | `indic_transliteration.sanscript.HK` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_IAST` | `indic_transliteration.sanscript.IAST` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ISO` | `indic_transliteration.sanscript.ISO` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ISO_VEDIC` | `indic_transliteration.sanscript.ISO_VEDIC` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ORIYA` | `indic_transliteration.sanscript.ORIYA` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_SLP1` | `indic_transliteration.sanscript.SLP1` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_TAMIL` | `indic_transliteration.sanscript.TAMIL` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_TAMIL_SUB` | `indic_transliteration.sanscript.TAMIL_SUB` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_TAMIL_SUP` | `indic_transliteration.sanscript.TAMIL_SUP` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_TITUS` | `indic_transliteration.sanscript.TITUS` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_WX` | `indic_transliteration.sanscript.WX` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_بينجالي` | `indic_transliteration.sanscript.BENGALI` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_تيلوجو` | `indic_transliteration.sanscript.TELUGU` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_جرانثا` | `indic_transliteration.sanscript.GRANTHA` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_جوجاراتي` | `indic_transliteration.sanscript.GUJARATI` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_جورموخي` | `indic_transliteration.sanscript.GURMUKHI` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_جونجالا_GONDI` | `indic_transliteration.sanscript.GUNJALA_GONDI` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ديفاناجاري` | `indic_transliteration.sanscript.DEVANAGARI` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ORIYA` | `indic_transliteration.sanscript.schemes.brahmic.ORIYA` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_TAMIL` | `indic_transliteration.sanscript.schemes.brahmic.TAMIL` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_TAMIL_SUB` | `indic_transliteration.sanscript.schemes.brahmic.TAMIL_SUB` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_TAMIL_SUP` | `indic_transliteration.sanscript.schemes.brahmic.TAMIL_SUP` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_اكسينت_اكسينتس_باتيرن` | `indic_transliteration.sanscript.schemes.brahmic.accent.ACCENTS_PATTERN` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم_اكسينتس` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme.ACCENTS` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_براهميك_ستشيم_يوجافاهاس` | `indic_transliteration.sanscript.schemes.brahmic.BrahmicScheme.YOGAVAAHAS` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_بينجالي` | `indic_transliteration.sanscript.schemes.brahmic.BENGALI` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_تيلوجو` | `indic_transliteration.sanscript.schemes.brahmic.TELUGU` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_جرانثا` | `indic_transliteration.sanscript.schemes.brahmic.GRANTHA` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_جوجاراتي` | `indic_transliteration.sanscript.schemes.brahmic.GUJARATI` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_جورموخي` | `indic_transliteration.sanscript.schemes.brahmic.GURMUKHI` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_جونجالا_GONDI` | `indic_transliteration.sanscript.schemes.brahmic.GUNJALA_GONDI` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري` | `indic_transliteration.sanscript.schemes.brahmic.DEVANAGARI` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_ALL_بونكتواتيونس` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_ALL_PUNCTUATIONS` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_BASE_BLOCK` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_BASE_BLOCK` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_GURU_ديبيندينت_VOWEL` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_GURU_DEPENDENT_VOWEL` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_GURU_ينديبيندينت_VOWEL` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_GURU_INDEPENDENT_VOWEL` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_GURU_يوجافاها` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_GURU_YOGAVAAHA` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_MATRA` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_MATRA` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_MATRA_يوجافاها` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_MATRA_YOGAVAHA` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_NON_MATRA` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_NON_MATRA` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_NON_ديجيتس` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_NON_DIGITS` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_NON_ديجيتس_NON_DANDA` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_NON_DIGITS_NON_DANDA` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_OM` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_OM` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_SEP_بونكتواتيونس` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_SEP_PUNCTUATIONS` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_اكسينت` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_ACCENT` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_دانداس` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_DANDAS` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_ديبيندينت_VOWEL` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_DEPENDENT_VOWEL` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_ديجيتس` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_DIGITS` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_فيانجانا` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_VYANJANA` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_فيانجانا_ويثاوت_VOWEL` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_VYANJANA_WITHOUT_VOWEL` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_كونسونانت_موديفير` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_CONSONANT_MODIFIER` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_مانيبرافالا_MID_K_L` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_MANIPRAVALA_MID_K_L` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_ينديبيندينت_VOWEL` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_INDEPENDENT_VOWEL` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_يوجافاها` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_YOGAVAAHA` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ديفاناجاري_ستشيم_باتيرن_يوجافاها_2` | `indic_transliteration.sanscript.schemes.brahmic.DevanagariScheme.PATTERN_YOGAVAHA` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_كانادا` | `indic_transliteration.sanscript.schemes.brahmic.KANNADA` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_براهميك_ماليالام` | `indic_transliteration.sanscript.schemes.brahmic.MALAYALAM` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_HK` | `indic_transliteration.sanscript.schemes.roman.HK` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_HK_درافيديان` | `indic_transliteration.sanscript.schemes.roman.HK_DRAVIDIAN` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_IAST` | `indic_transliteration.sanscript.schemes.roman.IAST` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_ISO` | `indic_transliteration.sanscript.schemes.roman.ISO` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_ISO_VEDIC` | `indic_transliteration.sanscript.schemes.roman.ISO_VEDIC` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_SLP1` | `indic_transliteration.sanscript.schemes.roman.SLP1` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_SLP1_اكسينتيد` | `indic_transliteration.sanscript.schemes.roman.SLP1_ACCENTED` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_TITUS` | `indic_transliteration.sanscript.schemes.roman.TITUS` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_WX` | `indic_transliteration.sanscript.schemes.roman.WX` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_فيلثويس` | `indic_transliteration.sanscript.schemes.roman.VELTHUIS` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_وبتيترانس` | `indic_transliteration.sanscript.schemes.roman.OPTITRANS` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_وبتيترانس_درافيديان` | `indic_transliteration.sanscript.schemes.roman.OPTITRANS_DRAVIDIAN` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_يترانس` | `indic_transliteration.sanscript.schemes.roman.ITRANS` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_رومان_يترانس_درافيديان` | `indic_transliteration.sanscript.schemes.roman.ITRANS_DRAVIDIAN` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_فيسارجا_ابروكسيماتيون_AHA` | `indic_transliteration.sanscript.schemes.VisargaApproximation.AHA` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ستشيميس_فيسارجا_ابروكسيماتيون_H` | `indic_transliteration.sanscript.schemes.VisargaApproximation.H` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_فيلثويس` | `indic_transliteration.sanscript.VELTHUIS` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_كانادا` | `indic_transliteration.sanscript.KANNADA` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_كلي_وتيلس_ERROR_COLOR` | `indic_transliteration.sanscript_cli.utils.ERROR_COLOR` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_كلي_وتيلس_سوكسيس_COLOR` | `indic_transliteration.sanscript_cli.utils.SUCCESS_COLOR` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_كلي_وتيلس_وارنينج_COLOR` | `indic_transliteration.sanscript_cli.utils.WARNING_COLOR` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_كولكاتا` | `indic_transliteration.sanscript.KOLKATA` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_ماليالام` | `indic_transliteration.sanscript.MALAYALAM` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_وبتيترانس` | `indic_transliteration.sanscript.OPTITRANS` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_وبتيترانس_درافيديان` | `indic_transliteration.sanscript.OPTITRANS_DRAVIDIAN` | ثابت |
| `ينديك_ترانسليتيراتيون_سانسكريبت_يترانس` | `indic_transliteration.sanscript.ITRANS` | ثابت |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_شوشا_سينتينيل_I` | `indic_transliteration.font_converter.shusha.SENTINEL_I` | ثابت |
| `ينديك_ترانسليتيراتيون_فونت_كونفيرتير_شوشا_سينتينيل_REPHA` | `indic_transliteration.font_converter.shusha.SENTINEL_REPHA` | ثابت |

# Mystic Children (CK3 1.21) — карточка проекта

## Суть
Мод-коллекция мистических народов. Первый: «Дети Локи» (mc_loki_children), Исландия.
Все ключи — префикс mc_. Ваниль НЕ редактируется. Ошибки: logs/error.log, строки mc_.
Синтаксис сверять по ванильным файлам/docs/reference, НЕ угадывать.

## Зафиксированные решения
- Полигамия: partners = { number_of_spouses = 20 number_of_consorts = 20 }, плоско все ранги.
  Открытый вопрос: «до 20 всего» → возможно consorts = 0. Решить с владельцем.
- Дети граф+: скрытое годовое событие → модификатор mc_loki_fertility_blessing (fertility 0.30).
- Евгеника в tradition_mc_loki_blood — реальные модификаторы (см. «Проверенные факты»).
- Религия mc_lokism (НЕ начата): добродетели deceitful/eccentric/arbitrary/paranoid/fickle;
  грехи honest/just/trusting; stubborn НЕЙТРАЛЕН; тенет tenet_mc_tricksters_guile.
- Фестиваль Трикстера — отдельная цепочка евентов .0001–.0005 + решение, кулдаун 3 года;
  провал может выдать eccentric (он добродетель).
- Внешность: два этноса (белые/рыжие волосы), бледная кожа, тонкие черты, норвежские причёски.
  Голубой тинт — только culture-scoped декаль в portrait modifier (палитра кожи синего не имеет).

## Статус
Готово: каркас, конвейер локализации, культура (ванильные столпы, created 800, parents norse),
две традиции (2/5 слотов), скелет события плодовитости, черновики этносов.

## Известные баги (чинить первыми)
1. mc_fertility.0001: нет type = character_event.
2. Глаза-провалы: цветовые гены — доли 0–1 (Y глаз: 0 светлее, 1 темнее); целые клампятся в 1.
   Фикс: eye_color = { 0.4 0.6 }; страховка: portrait modifier color modify x 0.3 y -0.8, priority 120.
   skin_color/hair_color РАБОТАЮТ — не трогать.
3. mc_loki_hair.txt: template = male_hair_norse и т.п. — заглушки; точные subgroup из portrait editor (pe).
4. Невалидные морфы: gene_bs_nose_width, gene_bs_cheekbone_height, body_thin. Валидные:
   cheek_width/jaw_width/chin_width/mouth_width/mouth_upper_lip_size/mouth_lower_lip_size/
   nose_tip_width/body_type (режим body_fat_head_fat_low).
5. Традиции без is_shown — любая культура/ИИ может купить; добавить OR-список mc_-культур.
6. cost плоский 1500 → ванильный паттерн (docs/reference/KB_societal_traditions.txt).
7. layers не заданы → случайные иконки; паттерн там же в KB.
8. Иконка fertility_positive не сверена (фолбэк health_positive).

## Очередь
внешность → history Исландии (867/1066) → религия mc_lokism + святые места → евенты фестиваля →
голубая декаль, фирменные иконки, supported_version.

## Проверенные факты (не переугадывать)
- localization: папка localization (через Z!), russian/, суффикс _l_russian.yml, UTF-8 BOM,
  первая строка l_russian:, формат ` key:0 "текст"`; переопределение ванили только через replace/;
  читается только при старте игры.
- культура 1.21: графика списками coa_gfx/building_gfx/clothing_gfx/unit_gfx; имя = сам ключ;
  collective_noun = основа прилагательного («Локианск»), UI сам дописывает «ая культура/эстетика».
- традиции: parameters — произвольные флаги (читаются has_cultural_parameter); partners
  переопределяет лимиты веры; слоты 5 + по 1 за эру.
- генетика (дословно из ванили): positive_inactive_inheritance_chance, positive_random_genetic_chance,
  negative_inactive_inheritance_chance, negative_random_genetic_chance, genetic_trait_strengthen_chance,
  inbreeding_chance. inherit_chance/both_parent_has_trait_inherit_chance — поля черты, НЕ модификаторы.
- portrait modifiers: gfx/portraits/portrait_modifiers/; usage/priority/dna_modifiers
  (accessory|color|morph)/weight; больший priority перекрывает.
- религии 1.21 (реворк): faith_types/religion_types/rite_types; добродетели/грехи в блоке traits;
  брак — параметр number_of_consorts.
- on_action: переопределение ванильного пульса лишь добавляет события в список.

## Git-правила
- Перед правкой: читать ТЕКУЩИЕ файлы репо + git log; сниппеты из чатов могут устареть.
- 1 логическое изменение = 1 коммит; префиксы culture:/religion:/events:/loc:/gfx:/fix:.
- Фича-ветки; мерж только после проверки в игре и чистого error.log (без новых mc_-строк).
- Не снимать BOM с .yml; не трогать ваниль; ключи mc_.
- Теги стабильных состояний: v0.1-culture-core и далее.
- Границы зон: этот чат ведёт [ЗОНА]; чужие файлы параллельно не править.
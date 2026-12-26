# [GAMMA 0.9.5 / 0.9.5.1] DX8/DX9 Fix Pack + Mosin Nagant Port

**Author:** K.S.T. (Discord: Trim)

> **EN:** Fix pack for GAMMA 0.9.5 / 0.9.5.1 DX8/DX9 (static lighting). **TWO BUILDS IN ONE ARCHIVE:** folder "0.9.5" and folder "0.9.5.1" - install from the folder matching YOUR GAMMA version. Part 1 (required): textures to DXT5 (105 on 0.9.5 / 57 on 0.9.5.1) - restores missing weapon textures and icons; removes white square UI markers (DotMarks); quarantines Mosin, SVT-40, AVT-40 from loadouts/traders/loot/stashes to stop equip crashes. Part 2 (optional): returns the Mosin with new model, animations, iron sights and 2D PU scope. Works on DX8 and DX9.

> **RU:** Фикс для GAMMA 0.9.5 / 0.9.5.1 DX8/DX9 (статическое освещение). **ДВЕ СБОРКИ В ОДНОМ АРХИВЕ:** папка "0.9.5" и папка "0.9.5.1" - ставь из папки СВОЕЙ версии GAMMA. Часть 1 (обязательная): текстуры в DXT5 (105 на 0.9.5 / 57 на 0.9.5.1) - возвращает пропавшие текстуры и иконки оружия; убирает белые квадраты маркеров (DotMarks); карантин Мосина, СВТ-40, АВТ-40 (лоадауты/трейдеры/лут/тайники) убирает вылеты при экипировке. Часть 2 (по желанию): возвращает Мосина с новой моделью, анимациями, железной мушкой и 2D-прицелом PU. Работает на DX8 и DX9.

---

## TWO VERSIONS / ДВЕ ВЕРСИИ

**EN:** The archive contains: `0.9.5` (mods for GAMMA 0.9.5), `0.9.5.1` (mods for GAMMA 0.9.5.1), `Screen` (MO2 load-order screenshot) and this README. Open the folder that matches YOUR GAMMA version and take BOTH mods from it. Never mix files between the two version folders.

**UPGRADING:** if you previously installed the 0.9.5 patch and then updated GAMMA to 0.9.5.1 - FIRST DELETE the old `ZZZ_DX9_Fix` and `ZZZ_DX9_Mosin_Port` folders from `GAMMA\mods` (in MO2: right-click each mod -> Remove), THEN install the new ones from the `0.9.5.1` folder, enable them, set the order and delete shader_cache. Keeping the old 0.9.5 mods on 0.9.5.1 is NOT supported: the old quarantine does not know the new 0.9.5.1 spawn/trade locations.

**RU:** В архиве: `0.9.5` (моды для GAMMA 0.9.5), `0.9.5.1` (моды для GAMMA 0.9.5.1), `Screen` (скриншот порядка MO2) и этот README. Открой папку СВОЕЙ версии GAMMA и бери из неё ОБА мода. Не смешивай файлы из разных папок версий.

**ОБНОВЛЕНИЕ:** если раньше стоял патч под 0.9.5 и ты обновил GAMMA до 0.9.5.1 - СНАЧАЛА УДАЛИ старые папки `ZZZ_DX9_Fix` и `ZZZ_DX9_Mosin_Port` из `GAMMA\mods` (в MO2: правый клик по моду -> Remove), ЗАТЕМ поставь новые из папки `0.9.5.1`, включи их, выстави порядок и удали shader_cache. Оставлять старые моды 0.9.5 на 0.9.5.1 НЕЛЬЗЯ: старый карантин не знает новых мест спавна/торговли 0.9.5.1.

---

## ENGLISH

A two-part fix pack for S.T.A.L.K.E.R. G.A.M.M.A. 0.9.5 / 0.9.5.1, built for the official "G.A.M.M.A. DX8 and DX9" profile (static lighting). Compatible with both DX8 and DX9 renderers. Designed for low-end PCs where DX11 is simply not an option.

Addresses the four known DX8/DX9 issues listed in the official GAMMA support channel:

1. Crash when equipping the SVT-40;
2. Crash when equipping the Mosin Nagant from the starting loadout;
3. Missing weapon textures;
4. Missing weapon icons.

### PART 1 - ZZZ_DX9_Fix (required)

**0.9.5 build:** converts 105 textures into DX9-safe DXT5, bringing back the missing weapon textures and icons: MSBS Grot (25, incl. tan variants), XM4 (38, incl. Classic), UDP-9 (14, incl. the DX8 magazine variant), 9x19 Parabellum ammo (3), scopes and reticles (19: ACOG 4x32 + mount, SpecterDR, CQBSS + mount, Trijicon RMR, SP34/SP34ROF in black/FDE, Razor HD incl. the RWAP retexture, LCO, 1P78 reticle, VSSK scope, HOWA20 scope, scope raiser), Gauss rifle (2), artefact belt scroller arrows (1), blood pool VFX (1), canned food interior (1), transparent UI placeholder (1).

**0.9.5.1 build:** same idea, rebuilt from the new 0.9.5.1 sources - 57 textures: Grot 1 (lazer.dds only; the rest of Grot is now fixed by the mod itself - reinstall "490- MSBS Grot - Bert" in MO2 with the DX9 patch option enabled), XM4 17 (bump maps), UDP-9 14 (incl. the DX8 magazine variant), 9x19 gamma-patch bump 1, scopes/reticles 18, Gauss 2, belt arrows 1, blood pool 1, canned food interior 1, transparent UI placeholder 1.

**Bonus fix - white square markers on DX8/DX9 (Interaction Dot Marks):** on these renderers an "empty" UI texture is drawn as a white square (e.g. on explosive barrels up close). The fix adds a fully transparent placeholder texture and patched copies of 3 DotMarks scripts that use it instead of an empty texture.

**Quarantine:** the Mosin Nagant, SVT-40 and AVT-40 are removed from starting loadouts, NPC loadouts, trader inventories, loot and stashes. 0.9.5 build: 65 config copies. 0.9.5.1 build: 17 config copies rebuilt from the new pools, covering the new 0.9.5.1 locations (trade presets, weapon parts, fetch list, arti unjam sounds, hideout furniture item offsets) as well as loadouts/traders/loot/stashes. The weapon sections themselves are preserved, so no "can't open section" errors occur. This eliminates the equip crashes entirely.

> **NOTE:** spawning a quarantined weapon through the debug menu will still crash the game. This is expected behaviour - these guns are isolated, not repaired.

### PART 2 - ZZZ_DX9_Mosin_Port (optional)

Brings the Mosin Nagant back into the game: a new first-person model taken from the DX11 3DSS pack, complete with its native animations, converted textures, sounds and camera animations. Iron sights work as intended. With the PU scope attached, a physical scope tube appears on the weapon (the classic BWRR model), along with a 2D scope overlay with zoom. The 0.9.5 build restores the Mosin to 10 upstream pool files; the 0.9.5.1 build to all 16 (incl. the new 0.9.5.1 locations).

**Limitations:** the silencer cannot be used while the PU scope is attached; the model and hand position change when attaching or removing the scope; true 3D scopes are not possible on DX8/DX9. The SVT-40 and AVT-40 remain quarantined. Disabling Part 2 simply returns the Mosin to quarantine - Part 1 keeps working on its own.

### INSTALL

1. Open the archive folder matching YOUR GAMMA version ("0.9.5" or "0.9.5.1") and unpack BOTH mod folders from it into `GAMMA\mods` (gamedata must be in each mod's root). Upgrading from the old patch? DELETE the old ZZZ_DX9_Fix / ZZZ_DX9_Mosin_Port folders first (see TWO VERSIONS above).
2. MO2 -> F5 -> enable both mods.
3. Put BOTH at the very bottom of the list: ZZZ_DX9_Fix second-to-last, ZZZ_DX9_Mosin_Port LAST (below the fix). See the "Screen" folder.
4. Delete `Anomaly\appdata\shader_cache`.
5. 0.9.5.1 only: reinstall "490- MSBS Grot - Bert" with the DX9 patch option (right-click -> Reinstall).
6. Launch only through MO2 (DX8 or DX9, static lighting).

Built for GAMMA 0.9.5 and 0.9.5.1

### CREDITS

All assets belong to their original authors; this pack only converts/repackages them for DX8/DX9: Bert (MSBS Grot), KeatonB_08 (XM4), Pilliii (UDP-9), Meowie (Sights & Optics Retexture), Napolemon (Thick Russian Reticles), Redotix99 & Andtheherois & party50 (3DSS), andtheherois (Immaculate Munitions), Blindside (BWRR), Blackgrowl (SVT-40/AVT-40), Kute (Items Model Drop), Demonized (Artefacts Belt Scroller), Catspaw (Interaction Dot Marks), BOTZ/YAWM (Particles Cinematic VFX) and all respective GAMMA mod authors. Conversion: Microsoft texconv (DirectXTex). Scripts written with AI assistance. Contact me for removal/changes.

Thanks to GSC Game World, the Anomaly developers and the GAMMA modding community.

### CHANGELOG

- **v1.2** - two builds in one archive: "0.9.5" (unchanged v1.1) + new "0.9.5.1" (57 textures; Grot now fixed by its own mod via the 490 DX9 install option; quarantine rebuilt from 17 new pools incl. new 0.9.5.1 locations; Mosin port covers all 16 upstream pools). Upgrading: delete the old mod folders first.
- **v1.1** - DotMarks white-square fix for DX8/DX9 (transparent placeholder texture + 3 patched script copies); texture count 104 -> 105. Mosin part unchanged.
- **v1.0** - initial release.

---

## РУССКИЙ

Фикс-пак из двух частей для S.T.A.L.K.E.R. G.A.M.M.A. 0.9.5 / 0.9.5.1, созданный для официального профиля "G.A.M.M.A. DX8 and DX9" (статическое освещение). Работает на обоих рендерах — и DX8, и DX9. Рассчитан на слабые ПК, где DX11 попросту недоступен.

Устраняет четыре известных бага DX8/DX9, перечисленных в официальном канале поддержки GAMMA:

1. Вылет при экипировке СВТ-40;
2. Вылет при экипировке Мосина из стартового набора;
3. Пропавшие текстуры оружия;
4. Пропавшие иконки оружия.

### ЧАСТЬ 1 - ZZZ_DX9_Fix (обязательная)

**Сборка 0.9.5:** переводит 105 текстур в безопасный для DX9 формат DXT5, возвращая на место пропавшие текстуры и иконки: MSBS Grot (25, включая tan-варианты), XM4 (38, включая Classic), UDP-9 (14, включая DX8-вариант магазина), патроны 9x19 Parabellum (3), прицелы и сетки (19: ACOG 4x32 с креплением, SpecterDR, CQBSS с креплением, Trijicon RMR, SP34/SP34ROF в чёрном и FDE-исполнении, Razor HD включая ретекстуру RWAP, LCO, сетка 1P78, прицел ВССК, прицел HOWA20, переходник scope raiser), гаусс-пушка (2), стрелки прокрутки пояса артефактов (1), эффект лужи крови (1), внутренняя поверхность консервной банки (1), прозрачная заглушка для интерфейса (1).

**Сборка 0.9.5.1:** та же идея, пересобранная из новых источников 0.9.5.1 - 57 текстур: Grot 1 (только lazer.dds; остальной Grot теперь чинится самим модом - переустанови "490- MSBS Grot - Bert" в MO2 с включённой опцией DX9 patch), XM4 17 (bump-карты), UDP-9 14 (включая DX8-вариант магазина), 9x19 gamma-patch bump 1, прицелы/сетки 18, гаусс 2, стрелки пояса 1, лужа крови 1, банка 1, прозрачная заглушка 1.

**Бонус-фикс - белые квадраты маркеров на DX8/DX9 (Interaction Dot Marks):** на этих рендерах «пустая» UI-текстура рисуется белым квадратом (например, на взрывных бочках вблизи). Фикс добавляет полностью прозрачную текстуру-заглушку и исправленные копии 3 скриптов DotMarks, которые используют её вместо пустой текстуры.

**Карантин:** Мосин, СВТ-40 и АВТ-40 исключены из стартовых наборов, лоадаутов NPC, ассортимента торговцев, лута и тайников. Сборка 0.9.5: 65 копий конфигов. Сборка 0.9.5.1: 17 копий конфигов, пересобранных из новых пулов и покрывающих новые места 0.9.5.1 (пресеты торговли, запчасти оружия, fetch list, звуки разклинивания, оффсеты предметов мебели убежища), а также лоадауты/трейдеров/лут/тайники. Сами секции оружия сохранены, поэтому ошибок "can't open section" не возникает. Вылеты при экипировке устранены полностью.

> **ВАЖНО:** спавн карантинного оружия через дебаг-меню по-прежнему приводит к вылету. Это ожидаемое поведение — стволы изолированы, а не починены.

### ЧАСТЬ 2 - ZZZ_DX9_Mosin_Port (по желанию)

Возвращает Мосина в игру: новая модель от первого лица из DX11-пака 3DSS вместе с её родными анимациями, конвертированными текстурами, звуками и анимациями камеры. Мушка и целик работают как положено. С установленным прицелом PU на стволе появляется физическая труба прицела (классическая модель BWRR), а при прицеливании — 2D-сетка с зумом. Сборка 0.9.5 возвращает Мосина в 10 апстрим-пулов; сборка 0.9.5.1 — во все 16 (включая новые места 0.9.5.1).

**Ограничения:** с установленным PU глушитель недоступен; при установке и снятии прицела меняются модель и положение рук; полноценные 3D-прицелы на DX8/DX9 невозможны. СВТ-40 и АВТ-40 остаются в карантине. Если отключить вторую часть, Мосин просто вернётся в карантин — первая часть продолжит работать самостоятельно.

### УСТАНОВКА

1. Открой в архиве папку СВОЕЙ версии GAMMA ("0.9.5" или "0.9.5.1") и распакуй из неё ОБЕ папки модов в `GAMMA\mods` (gamedata должна быть в корне каждого мода). Обновляешься со старого патча? СНАЧАЛА УДАЛИ старые папки ZZZ_DX9_Fix / ZZZ_DX9_Mosin_Port (см. «ДВЕ ВЕРСИИ» выше).
2. MO2 -> F5 -> включи оба мода.
3. ОБА мода - в самый низ списка: ZZZ_DX9_Fix предпоследний, ZZZ_DX9_Mosin_Port ПОСЛЕДНИЙ (ниже фикса). См. папку "Screen".
4. Удали `Anomaly\appdata\shader_cache`.
5. Только для 0.9.5.1: переустанови "490- MSBS Grot - Bert" с опцией DX9 patch (правый клик -> Reinstall).
6. Запуск только через MO2 (DX8 или DX9, статическое освещение).

Сделано для GAMMA 0.9.5 и 0.9.5.1

### КРЕДИТЫ

Все ассеты принадлежат их авторам; пак лишь конвертирует/переупаковывает их для DX8/DX9: Bert (MSBS Grot), KeatonB_08 (XM4), Pilliii (UDP-9), Meowie (Sights & Optics Retexture), Napolemon (Thick Russian Reticles), Redotix99 & Andtheherois & party50 (3DSS), andtheherois (Immaculate Munitions), Blindside (BWRR), Blackgrowl (СВТ-40/АВТ-40), Kute (Items Model Drop), Demonized (Artefacts Belt Scroller), Catspaw (Interaction Dot Marks), BOTZ/YAWM (Particles Cinematic VFX) и все авторы соответствующих модов GAMMA. Конвертация: Microsoft texconv (DirectXTex). Скрипты написаны с помощью ИИ. По вопросам удаления/изменений - пишите мне.

Спасибо GSC Game World, разработчикам Anomaly и моддинг-сообществу GAMMA.

### ИСТОРИЯ ВЕРСИЙ

- **v1.2** - две сборки в одном архиве: "0.9.5" (без изменений, v1.1) + новая "0.9.5.1" (57 текстур; Grot чинится своим модом через DX9-опцию 490; карантин пересобран из 17 новых пулов, включая новые места 0.9.5.1; порт Мосина покрывает все 16 апстрим-пулов). Обновление: сначала удали старые папки модов.
- **v1.1** - фикс белых квадратов маркеров DotMarks на DX8/DX9 (прозрачная заглушка + 3 исправленные копии скриптов); число текстур 104 -> 105. Часть с Мосиным без изменений.
- **v1.0** - первый релиз.

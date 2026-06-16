[← Home](Home)

---

# Path of Exile 2 — Словарь тегов клиентских строк

Полный список тегов, извлечённых из `clientstrings.json` и `clientstrings2.json`.
Эти теги используются движком рендеринга UI игры для форматирования системных сообщений, тултипов, описаний предметов и прочего текста.

---

## Обзор синтаксиса тегов

| Синтаксис | Описание |
|-----------|----------|
| `<tag>{содержимое}` | Применяет форматирование/цвет к `содержимому` |
| `</tag>` | Закрывает тег (редко, обычно содержимое ограничено фигурными скобками) |
| `<<icon>>` | Вставляет инлайн-иконку/глиф |
| `<colour:name>{содержимое}` | Именованный вариант цвета |
| `<rgb(r,g,b)>{содержимое}` | Точный RGB-цвет |
| `<fg:rgb(r,g,b)>{содержимое}` | Цвет переднего плана (foreground) |
| `<size:N>{содержимое}` | Размер шрифта (абсолютный или относительный с `+`/`-`) |
| `<font:'name'>{содержимое}` | Конкретный шрифт |
| `<outlinecolour:name>{содержимое}` | Цвет обводки/свечения текста |
| `<itemvisual:Id>` | Инлайн-иконка предмета по ID из dat-файла |
| `[Key\|Отображаемый текст]` | Гиперссылка / тултип-ссылка (ведёт на игровую концепцию) |
| `{0}`, `{1}`, ... | Подстановочные значения (форматирование строк) |
| `<if:M>{...}<elif:F>{...}<else>{...}` | Условный текст по роду (гендеру) |

---

## 1. Цветовые теги (именованные цвета)

Окрашивают заключённый в них текст. Соответствуют цветовой палитре редкости/интерфейса игры.

| Тег | Предполагаемый цвет | Назначение / Контекст |
|-----|---------------------|----------------------|
| `<white>` | `#FFFFFF` Белый | Стандартное выделение текста, метки характеристик |
| `<red>` | `#FF0000` Красный | Предупреждения, ошибки, смерть в хардкоре, осквернённые предметы, штрафы |
| `<green>` | `#00FF00` Зелёный | Положительные эффекты, бонусы масштабирования уровня, готовность урожая |
| `<yellow>` | `#FFFF00` Жёлтый | Предостережения, индикаторы стандартных лиг, предупреждения MTX |
| `<grey>` | `#808080` Серый | Приглушённый/вторичный текст, наследие, описания |
| `<aqua>` | `#00FFFF` Аква/Бирюзовый | Названия инфузированных уровней карт |
| `<dodgerblue>` | `#1E90FF` Голубой | Бонусы испытаний Секхемы, положительные модификаторы |
| `<atlaswhite>` | Почти белый | UI Атласа/эндгейм-карт (заголовки обмена/результатов) |
| `<kalguurlightgrey>` | Светло-серый | Числа соотношений на бирже валют |
| `<goldvalue>` | Золотой/янтарный | Отображение количества золота |

**Примеры:**
```
<white>{Bonus:} Kill boss of <magic>{magic} version of this map
    (Id: AtlasNodeHoverObjectiveMagic)
    — "Бонус: убить босса magic-версии этой карты"

<red>{Failed to load the shop. Try again in a few minutes.}
    (Id: ShopPanelError)
    — "Не удалось загрузить магазин. Попробуйте через несколько минут."

<green>{Fully-grown and ready to Harvest}
    (Id: HarvestSeedReady)
    — "Полностью выросло и готово к сбору"

<yellow>{This setting is not used while you have an MTX variation equipped}
    (Id: UIOptionsDefaultCursorMTXEquippedWarning)
    — "Эта настройка не используется, пока экипирован MTX-вариант"

<grey>{(Legacy)}
    (Id: TradeMarketLegacyItem)
    — "(Наследие)" — метка устаревших предметов

<aqua>{Infused}
    (Id: MapTierInfusedName)
    — "Инфузированный" — метка инфузированных карт

<dodgerblue>{+5% to [ElementalDamage|Elemental] [Resistances|Resistances]}
    (Id: SevenSekhemasDesc01)
    — "+5% к стихийным сопротивлениям"

<atlaswhite>{{Exchanging}} 3x {0} Items
    (Id: MobileUpgradeMapOffer)
    — "Обмен: 3x предмета"

<<village_gold>> <goldvalue>{{{0}}}
    (Id: CurrencyExchangeGoldCost)
    — Иконка золота + количество

{0} <kalguurlightgrey>{{{1}}} : <kalguurlightgrey>{{{2}}}
    (Id: CurrencyExchangeRatio)
    — Соотношение обмена валюты
```

## 2. Цвета редкости предметов

Стандартная цветовая схема редкости PoE для названий предметов и связанного текста.

| Тег | Предполагаемый цвет | Назначение |
|-----|---------------------|-----------|
| `<normal>` | `#C8C8C8` Серо-белый | Предметы нормальной редкости, обычный текст тултипов, полоска опыта |
| `<magic>` | `#8888FF` Синий | Предметы магической редкости, задания на магические карты |
| `<rare>` | `#FFFF77` Жёлтый | Предметы редкой редкости, задания на редкие карты |
| `<unique>` | `#AF6025` Оранжево-коричневый | Предметы уникальной редкости, названия уникального снаряжения |
| `<rareitem>` | Жёлтый (rare) | Названия редких предметов конкретно (результаты рекомбинатора) |
| `<currencyitem>` | `#AA9E82` Кожано-бежевый | Названия валютных предметов, заголовки режима редактирования убежища |
| `<questitem>` | `#4AE63A` Квестовый зелёный | Названия квестовых предметов (ядра душ, генераторы, медальоны) |
| `<corrupted>` | `#D20000` Тёмно-красный | Осквернённый предмет, штрафы осквернения, модификаторы осквернённых карт |
| `<enchanted>` | `#B4B4FF` Светло-голубо-фиолетовый | Текст зачарований/зачарованных модификаторов |
| `<legacy>` | Приглушённый | Предметы/сообщения эпохи Leaguestone |

**Примеры:**
```
Level {1} <normal>{{({0}{2}%)}}
    (Id: ExperienceBarPopup1)
    — "Уровень X (Y%)" — полоска опыта

Kill boss of <magic>{magic} or higher version of this map
    (Id: AtlasNodeHoverObjectiveMagic)
    — "Убить босса магической или более высокой версии карты"

Kill boss of <rare>{rare} version of this map
    (Id: AtlasNodeHoverObjectiveRare)
    — "Убить босса редкой версии карты"

Has <unique>{{{0}}} Equipped
    (Id: EntityInfoRogueExileUniqueItem)
    — "Экипировано: (уникальное)" — информация о рога-изгнаннике

<rareitem>{Recombination Succeeded}
    (Id: RecombinatorUILastResultLabelSuccess)
    — "Рекомбинация успешна"

<currencyitem>{Edit Mode Controls:} To move an object, drag it...
    (Id: HUDHideoutInformationHoverText)
    — Заголовок управления режимом редактирования убежища

<questitem>{Large Soul Core}
    (Id: ObjectDisplayTextVaalBossGem)
    — "Большое ядро души" — название квестового предмета

Kill boss of <corrupted>{corrupted} <rare>{rare} version of this map
    (Id: AtlasNodeHoverObjectiveCorruptedRare)
    — "Убить босса осквернённой редкой версии карты"

<enchanted>{Monsters have +30% chance to Coalesce Corruption}
    (Id: ExpeditionBeastSkinBody)
    — "Монстры имеют +30% шанс сгущения порчи"

<legacy>{{{0} level is too low to be applied to this area.}}
    (Id: LeaguestoneTabLevelTooLowNote)
    — "Уровень слишком низок для применения к этой области"
```

## 3. Теги форматирования текста

Структурное форматирование: жирность, стиль, размер шрифта.

| Тег | Эффект | Контекст |
|-----|--------|---------|
| `<b>` | **Жирный** | Заголовки секций в тултипах |
| `<i>` / `<I>` | *Курсив* | Дополнительная информация, "Нажмите Пробел для пропуска" |
| `<italic>` | *Курсив* (полное имя) | Метки немасштабируемых значений, описания гнёзд |
| `<bold>` | **Жирный** (полное имя) | Критические предупреждения ("ВСЕ" при миграции), названия лиг |
| `<underline>` | Подчёркнутый текст | Названия навыков от предметов |
| `<bigger>` | Увеличенный шрифт | Метки кнопок геймпада, заголовки всплывающих окон |
| `<smaller>` | Уменьшённый шрифт | Дополнительные описания, информация Delve |
| `<title>` | Стиль заголовка (крупный + цветной) | Заголовки всплывающих окон |
| `<subtitle>` | Стиль подзаголовка | Названия режимов нацеливания |
| `<n>` / `<N>` | Подсветка инлайн-клавиши | Отображение клавиш в обучении |
| `<default>` | Сброс к стилю по умолчанию | Возвращает форматирование к базовому после цветных секций |

**Примеры:**
```
<b>{Windowed:} The Game will run in a resizable window
    (Id: GraphicsTabModePopup)
    — "Оконный режим:" — жирный заголовок секции

You will <b>{{gain}}: {0}   You will <b>{{lose}}: {1}
    (Id: BanditRespecDiffText)
    — "Вы получите: ... Вы потеряете: ..."

<I>{Press }<rgb(255, 255, 255)>{Spacebar}<I>{ to skip}
    (Id: SkipCutsceneLabel)
    — "Нажмите Пробел для пропуска" — курсив

<italic>{<rgb(170,170,170)>{ - Unscalable Value}}
    (Id: DescriptionLabelFixedValueStat)
    — "Немасштабируемое значение" — серый курсив

migrate <colour:red>{<bold>{ALL}} of your characters
    (Id: SSFMigrationConfirmationMessageChar)
    — "перенести ВСЕХ ваших персонажей" — красный жирный

Grants Skill: <underline>{{Level {1} {0}}}
    (Id: ItemDisplayGrantedSkill)
    — "Даёт навык: Уровень X Имя" — подчёркнутый

<bigger>{<title>{Ritual Favours}}
    (Id: RitualRewardWindowHelpPopup)
    — "Ритуальные услуги" — крупный заголовок

<smaller>{<default>{Explore the Azurite Mine by Delving...}}
    (Id: DelveMapInfo)
    — Мелкий текст описания Delve

<subtitle>{Melee} Precise and responsive targeting.
    (Id: GamepadTargetingMeleeDescription)
    — "Ближний бой" — подзаголовок режима нацеливания

Press <normal>{{<n>{{{0}}}}} to allocate your Skill Point
    (Id: TutorialLevelUp)
    — "Нажмите {клавиша} для распределения очка навыков"

<default>{- Type multiple keywords by separating them with a space}
    (Id: StashPanelSearchInfo)
    — Сброс форматирования к обычному стилю
```

## 4. Параметрические теги

Теги, принимающие значение через разделитель `:`.

### 4.1 Теги размера `<size:ЗНАЧЕНИЕ>`

| Значение | Смысл | Контекст |
|----------|-------|---------|
| `<size:3>` | Очень мелкий (3pt) | Разделитель строк в тултипах настроек графики |
| `<size:20>` | Средний (20pt) | Подзаголовок счётчика воспоминаний Синтеза |
| `<size:29>` | Крупный (29pt) | Основной текст тултипов настроек графики |
| `<size:+5>` | Относительный: на 5pt больше | Заголовки очков навыков Атласа/Бреши/Ритуала |

**Примеры:**
```
Shadow + GI Quality<size:3>{
}<size:29>{
This setting controls the quality and performance cost...}
    (Id: GraphicsOptionsScreenspaceResolutionTooltip)
    — <size:3> = мелкий разрыв строки, <size:29> = основной текст

Placed Memories<default>{<size:20>{<i>{
Right click to erase memories from the map or queue}}}
    (Id: SynthesisPlacedMemoryCount)
    — Средний размер для подсказки

<size:+5>{<mavenfightpopuptitle>{<outlinecolour:mavenfightpopupglow>{Atlas Skill Points Acquired}}}
    (Id: AtlasSkillTreePointsCollectedTitle)
    — Увеличенный заголовок со свечением
```

### 4.2 Именованные цвета `<colour:ИМЯ>`

| Имя | Предполагаемый цвет | Контекст |
|-----|---------------------|---------|
| `<colour:red>` | Красный | Предупреждение миграции SSF, текст хардкор-лиг |
| `<colour:green>` | Зелёный | Статус "Выполнено" для целей карт/бонусов/пробуждения |
| `<colour:yellow>` | Жёлтый | Индикаторы стандартных лиг |
| `<colour:ancestralblue>` | Синий (анцестральный) | Сообщения о расходе предзнаменований |

**Примеры:**
```
<colour:red>{This operation can not be undone.}
    (Id: SSFMigrateConfirmationMessageAll)
    — "Эта операция необратима." — красное предупреждение

Atlas Map: <colour:green>{Complete}
    (Id: MapPopupAtlasMapComplete)
    — "Карта Атласа: Выполнено"

<colour:yellow>{This is the default Path of Exile league.}
    (Id: LeagueStandardAbyss)
    — "Это стандартная лига Path of Exile."

<colour:ancestralblue>{{{0} in your inventory has been consumed}}
    (Id: OmenConsumed1)
    — "{предмет} в вашем инвентаре был использован"
```

### 4.3 RGB-теги цвета `<rgb(R,G,B)>`

Точные значения цвета для конкретных элементов UI.

| Тег | Hex-приближение | Контекст |
|-----|-----------------|---------|
| `<rgb(255, 255, 255)>` | `#FFFFFF` Белый | Текст клавиш в обучении ("Spacebar") |
| `<rgb(220,220,220)>` | `#DCDCDC` Светло-серый | Названия слотов снаряжения в крафте лабиринта |
| `<rgb(214, 186, 139)>` | `#D6BA8B` Бежево-золотой | Текст завершённых осколков |
| `<rgb(241,228,194)>` | `#F1E4C2` Кремовый | Акцентный текст предметов/UI |
| `<rgb(207,177,95)>` | `#CFB15F` Золотой | Подсветка ценности/валюты |
| `<rgb(179,175,168)>` | `#B3AFA8` Тёплый серый | Ссылки в меню настроек |
| `<rgb(170,170,170)>` | `#AAAAAA` Серый | Описания немасштабируемых характеристик |
| `<rgb(134,125,134)>` | `#867D86` Приглушённый пурпурно-серый | Затемнённый текст UI |
| `<rgb(127, 127, 127)>` | `#7F7F7F` Средний серый | Счётчик незавершённых осколков |
| `<rgb(113,178,95)>` | `#71B25F` Мягкий зелёный | Отображение положительных характеристик |
| `<rgb(99,157,211)>` | `#639DD3` Мягкий голубой | Цветной текст информации/ссылок |
| `<rgb(204,92,92)>` | `#CC5C5C` Приглушённый красный | Мягкий текст предупреждений |
| `<rgb(208,94,94)>` | `#D05E5E` Приглушённый красный | Мягкий текст штрафов |
| `<rgb(155,55,55)>` | `#9B3737` Тёмно-красный | Сильный негатив/опасность |
| `<rgb(55,155,55)>` | `#379B37` Тёмно-зелёный | Сильный позитив/успех |
| `<rgb(0,255,0)>` | `#00FF00` Чистый зелёный | Яркий позитивный индикатор |

**Примеры:**
```
<I>{Press }<rgb(255, 255, 255)>{Spacebar}<I>{ to skip}
    (Id: SkipCutsceneLabel)
    — Белый цвет для названия клавиши

Use the skull on a pair of <rgb(220,220,220)>{Gloves}, <rgb(220,220,220)>{Boots} or a <rgb(220,220,220)>{Helmet}
    (Id: LabyrinthCraftingWindowDescriptionMap)
    — Светло-серый для названий слотов экипировки

<<TickIcon>> <rgb(214, 186, 139)>{{{0}}}
    (Id: SplinterInfoComplete)
    — Золотистый для завершённого осколка

<<DiamondIcon>> <rgb(127, 127, 127)>{{{0}}}
    (Id: SplinterInfoIncomplete)
    — Серый для незавершённого осколка

<italic>{<rgb(170,170,170)>{ - Unscalable Value}}
    (Id: DescriptionLabelFixedValueStat)
    — Серый курсив для немасштабируемого значения
```

### 4.4 Теги шрифта `<font:'ИМЯ'>`

| Шрифт | Контекст |
|-------|---------|
| `<font:'fontin'>` | Текст соотношений на бирже валют |
| `<font:'frizquadrataitc'>` | Неизвестно (Friz Quadrata — классический шрифт PoE) |
| `<font:'quikhand'>` | Рендеринг символа торговой марки PlayStation |

**Примеры:**
```
<font:'fontin'>{<italic>{<grey>{Select currency...}}}
    (Id: CurrencyExchangeMarketRatioTextWhenNoCurrencySelected)
    — Шрифт Fontin для подсказки выбора валюты

PlayStation<font:'quikhand'>{(TM)}Network
    (Id: XboxNetworkExitedOnJoinReasonRestrictedGeneral)
    — Спецшрифт для символа (TM)
```

### 4.5 Цвет переднего плана `<fg:rgb(R,G,B)>`

| Тег | Контекст |
|-----|---------|
| `<fg:rgb(255,0,0)>` | Красное предупреждение при наведении на кнопку привязки аккаунта |

**Пример:**
```
<fg:rgb(255,0,0)>{This will show an authentication link on screen.}
    (Id: LoginLinkAccountPromptWindowLinkAccountButtonHover)
    — "На экране отобразится ссылка для аутентификации" — красный текст
```

### 4.6 Цвет обводки `<outlinecolour:ИМЯ>`

| Имя | Контекст |
|-----|---------|
| `<outlinecolour:mavenfightpopupglow>` | Эффект свечения текста на заголовках дерева навыков Атласа/Бреши/Ритуала |

**Пример:**
```
<size:+5>{<mavenfightpopuptitle>{<outlinecolour:mavenfightpopupglow>{Atlas Skill Points Acquired}}}
    (Id: AtlasSkillTreePointsCollectedTitle)
    — "Получены очки навыков Атласа" — светящийся заголовок
```

### 4.7 Визуал предмета `<itemvisual:ID>`

| ID | Контекст |
|----|---------|
| `<itemvisual:CurrencyIdentification>` | Инлайн-иконка Свитка мудрости для консольного действия "Опознать" |

**Пример:**
```
Identify 1x<<itemvisual:CurrencyIdentification>>
    (Id: ConsoleActionIdentify)
    — "Опознать 1x [иконка свитка]"
```

## 5. Контекстные / семантические цветовые теги

Теги, представляющие игровое семантическое значение, а не просто цвет.

| Тег | Назначение |
|-----|-----------|
| `<valuedefault>` | Цвет отображения значений по умолчанию (PvP-статы, торговая информация, уведомления) |
| `<bracketvalues>` | Отображение значений в скобках, например "(3/5)" в счётчике камней поддержки |
| `<unmet>` | Подсветка невыполненных требований (красный/оранжевый для недостающих атрибутов) |
| `<sanctumcurse>` | Цвет названия недуга Санктума (тёмный/фиолетовый) |
| `<ultimatumnumber>` | Счётчики раундов/наград Ультиматума |
| `<craftpopuptitlehighlight>` | Подсвеченное имя модификатора в тултипе тира крафта |
| `<craftaffectremove>` | Оранжевый — модификатор БУДЕТ удалён крафтом |
| `<craftaffectreroll>` | Оранжевый — модификатор БУДЕТ перебросан крафтом |
| `<craftaffectwarning>` | Жёлтый — модификатор МОЖЕТ быть удалён крафтом |
| `<cxinfocolour>` | Цвет информационного текста биржи валют (секции инструкций) |
| `<mavenfightpopuptitle>` | Стилизация заголовка всплывающего окна Мэйвен/эндгейм-босса |
| `<tutorialgesture>` | Подсветка жестов мобильного обучения (тап, удержание, свайп) |

**Примеры:**
```
Point Change: <valuedefault>{{{0}}}
    (Id: PvPMatchPointChange)
    — "Изменение очков: X" — стандартный цвет значений

<valuedefault>{{{0}}} <bracketvalues>{{({1}/{2})}}
    (Id: SupportGemCountAttributeFormating)
    — "X (Y/Z)" — значение и счётчик в скобках

<valuedefault>{{{0}}} <unmet>{{({1}/{2})}}
    (Id: SupportGemCountAttributeFormatingInvalid)
    — "X (Y/Z)" — невыполненное требование (красноватый)

Afflicts you with <sanctumcurse>{{{0}}} on Entry
    (Id: SanctumCurseDescription)
    — "Накладывает на вас {недуг} при входе"

Round <ultimatumnumber>{{{0}/{1}}}
    (Id: UltimatumWindowRound)
    — "Раунд X/Y" — счётчик ультиматума

Prefix Modifier <craftpopuptitlehighlight>{{"{0}"}} (Tier: {1})
    (Id: AdvancedCraftingTierPrefixPopupTitle)
    — "Префикс-модификатор 'имя' (Тир: X)"

Modifiers in <craftaffectremove>{Orange} will be removed
    (Id: CraftAffectedModRemoveWarning)
    — "Модификаторы, выделенные оранжевым, будут удалены"

Modifiers in <craftaffectreroll>{Orange} will be rerolled
    (Id: CraftAffectedModRerollWarning)
    — "Модификаторы, выделенные оранжевым, будут переброшены"

Modifiers in <craftaffectwarning>{Yellow} may be removed
    (Id: CraftAffectedModPossibleRemoveWarning)
    — "Модификаторы, выделенные жёлтым, могут быть удалены"

<cxinfocolour>{How to get a Merchant's Tab:}
    (Id: AsyncTradeStashPanelHelpPopup)
    — "Как получить вкладку торговца:" — информационный цвет

<tutorialgesture>{[Tap]} to Sell Active
    (Id: MobileOptionsSingleTapToSell)
    — "[Тап] для продажи" — подсветка жеста
```

## 6. Условные теги

Условный текст по роду (гендеру) для локализации языков с грамматическим родом.

| Тег | Назначение |
|-----|-----------|
| `<if:M>` | Если субъект мужского рода |
| `<elif:F>` | Иначе если женского рода |
| `<elif:O>` | Иначе если средний род/объект |
| `<else>` | По умолчанию / множественное число |

**Пример:**
```
You must encounter {0} to unlock <if:M>{{him}}<elif:F>{{her}}<elif:O>{{it}}<else>{{them}} in your Hideout.
    (Id: HideoutMeetNPC)
    — "Вы должны встретить {NPC}, чтобы разблокировать его/её/это/их в вашем убежище."
    — Выбирает местоимение в зависимости от рода NPC
```

## 7. Инлайн-иконки `<<icon>>`

Иконки в двойных угловых скобках заменяются на графические глифы при рендеринге.

### 7.1 Иконки игрового UI

| Иконка | Описание |
|--------|----------|
| `<<village_gold>>` | Иконка золотой валюты |
| `<<bag_icon>>` | Иконка инвентаря/сумки (счётчик ставок) |
| `<<spirit_icon>>` | Иконка ресурса духа (стоимость миньона) |
| `<<spirit_resource_icon>>` | Иконка ресурса духа (вкладка управления) |
| `<<map_portal_icon>>` | Иконка портала карты / возрождения |
| `<<DiamondIcon>>` | Иконка ромба (незавершённый осколок) |
| `<<TickIcon>>` | Иконка галочки (завершённый осколок) |
| `<<endgame_objective_bullet_point>>` | Маркер списка для целей эндгейма |
| `<<incursion_temple_tokens>>` | Иконка токенов храма вторжения |

**Примеры:**
```
<<village_gold>> <goldvalue>{{{0}}}
    (Id: CurrencyExchangeGoldCost)
    — [иконка золота] количество

<<bag_icon>>{0}/{1}
    (Id: NpcBuyWindowRemainingNumberOfGamblesLabel)
    — [иконка сумки] X/Y — оставшиеся попытки

{0} Spirit  <<spirit_icon>>  required per Minion.
    (Id: GamepadSkillPanelSpiritCostPerMinion)
    — "X духа [иконка] требуется на миньона"

{0}x<<map_portal_icon>>Revives Remaining
    (Id: HUDMapPortalsRemainingN)
    — "Xx[иконка портала] возрождений осталось"

<<DiamondIcon>> <rgb(127, 127, 127)>{{{0}}}
    (Id: SplinterInfoIncomplete)
    — [ромб] серый текст — незавершённый осколок

<<TickIcon>> <rgb(214, 186, 139)>{{{0}}}
    (Id: SplinterInfoComplete)
    — [галочка] золотой текст — завершённый осколок

<<endgame_objective_bullet_point>>[MapBoss| Defeat {0}]
    (Id: EndgameObjectivesBoss)
    — [маркер] "Победить босса карты"

<<incursion_temple_tokens>> {0}/{1}
    (Id: IncursionTokenCount)
    — [иконка токена] X/Y
```

### 7.2 Иконки UI биржи валют

| Иконка | Описание |
|--------|----------|
| `<<market_ratio>>` | Иконка рыночного соотношения |
| `<<exchange_ratio>>` | Иконка соотношения обмена |
| `<<actual_ratio>>` | Иконка реального соотношения |
| `<<league_order>>` | Иконка лигового ордера |
| `<<open_order>>` | Иконка открытого ордера |
| `<<complete_order>>` | Иконка завершённого ордера |
| `<<take_item>>` | Иконка получения/забора предмета |
| `<<ritual_suspended>>` | Иконка приостановленного ритуала |

**Пример:**
```
<<market_ratio>> Market Ratio
<kalguurlightgrey>{{{0}}} : <kalguurlightgrey>{{{1}}}
    (Id: CurrencyExchangeMarketRatio)
    — "[иконка] Рыночное соотношение X : Y"
```

### 7.3 Иконки кнопок геймпада

| Иконка | Описание |
|--------|----------|
| `<<xbox_button_a>>` | Кнопка A (подтвердить/выделить) |
| `<<xbox_button_b>>` | Кнопка B (отмена/назад/вернуть) |
| `<<xbox_button_x>>` | Кнопка X (вставить гнездо/экипировать/улучшить) |
| `<<xbox_button_y>>` | Кнопка Y (удалить/выход) |
| `<<xbox_button_lb>>` | Левый бампер |
| `<<xbox_button_rb>>` | Правый бампер |
| `<<xbox_button_lt>>` | Левый триггер (атака без движения/Ctrl-клик) |
| `<<xbox_button_rt>>` | Правый триггер (атака/использование) |
| `<<xbox_button_lstick>>` | Нажатие левого стика (сравнение предметов) |
| `<<xbox_lstick>>` | Левый стик (навигация/переключение) |
| `<<xbox_button_rstick>>` | Нажатие правого стика (настройка/доп. инфо) |
| `<<xbox_button_menu>>` | Кнопка Menu (пропустить обучение/принять) |
| `<<xbox_button_view>>` | Кнопка View (открыть дерево пассивок/инвентарь) |
| `<<xbox_button_dpad_up>>` | D-pad вверх |
| `<<xbox_button_dpad_down>>` | D-pad вниз (переключить оверлей карты) |
| `<<xbox_button_dpad_right>>` | D-pad вправо (создать портал) |

**Примеры:**
```
<<xbox_button_a>> to allocate
    (Id: PassiveNodeAllocate)
    — "[A] для распределения"

Press <<xbox_button_b>> to return to the selection screen.
    (Id: CreateCharacterStateTitlebarHintChooseName)
    — "Нажмите [B] для возврата к экрану выбора"

Hold <<xbox_button_lt>> to attack without moving
    (Id: TutorialShiftAttack)
    — "Удерживайте [LT] для атаки без движения"

Attack the monster with <<xbox_button_rt>>.
    (Id: TutorialPlayerHasNotAttackedDirected)
    — "Атакуйте монстра кнопкой [RT]"

Press <<xbox_button_dpad_down>> to toggle the overlay map.
    (Id: TutorialShowMap)
    — "Нажмите [D-pad вниз] для переключения оверлейной карты"

Log Out <<xbox_button_y>>
    (Id: ConsoleFastLogOut)
    — "Выход [Y]"
```

### 7.4 Иконки действий геймпада

| Иконка | Описание |
|--------|----------|
| `<<gamepad_cycle_quest>>` | Действие переключения трекера квестов |
| `<<gamepad_end_delirium>>` | Действие досрочного завершения бреда |
| `<<gamepad_place_explosive>>` | Действие размещения взрывчатки экспедиции |
| `<<gamepad_ritual_shop>>` | Действие просмотра магазина ритуала |
| `<<gamepad_sanctum_map>>` | Действие просмотра прогресса Санктума |
| `<<gamepad_toggle_difficulty>>` | Действие переключения сложности босса |
| `<<gamepad_toggle_highlight>>` | Действие показа всех меток предметов |
| `<<gamepad_view_incursion_temple>>` | Действие просмотра храма вторжения |
| `<<targeting_mode_melee>>` | Иконка режима нацеливания ближнего боя |
| `<<targeting_mode_ranged>>` | Иконка режима нацеливания дальнего боя |

**Примеры:**
```
Bind <<gamepad_cycle_quest>> to Cycle Shown Quest
    (Id: GamepadCycleQuestTrackerNotBound)
    — "Назначьте [действие] для переключения отображаемого квеста"

<bigger>{<<gamepad_end_delirium>>} Bind skip action to end Delirium early.
    (Id: GamepadDeliriumHelpSkipUnbound)
    — "[действие] Назначьте действие пропуска для досрочного завершения бреда"

<bigger>{<<gamepad_toggle_highlight>>} Bind action to show all labels.
    (Id: GamepadHelpToggleHighlightUnbound)
    — "[действие] Назначьте действие для показа всех меток"

<bigger>{<<targeting_mode_melee>> Melee Mode}
    (Id: GamepadToggleSkillTargetingMeleePopup)
    — "[иконка ближнего боя] Режим ближнего боя"
```

## 8. Скобочные ссылки `[Key|Отображаемый текст]`

Гиперссылки / тултип-ссылки. `Key` ссылается на игровую концепцию, `Отображаемый текст` — то, что видит игрок. Клик/наведение показывает дополнительную информацию.

### 8.1 Основные игровые механики

| Ключ | Пример отображения | Описание |
|------|-------------------|----------|
| `[Accuracy]` | "Accuracy" | Механика рейтинга точности |
| `[Attack]` | "Attack" | Навыки типа атаки |
| `[Spell]` | "Spell" | Навыки типа заклинания |
| `[Block]` | "Block" | Механика шанса блока |
| `[Critical]` | "Critical" | Механика критического удара |
| `[Stun]` | "Stun" | Механика оглушения |
| `[Projectile]` | "Projectile" | Навыки типа снаряда |
| `[Strike]` | "Strikes" | Ближний бой типа удара |
| `[Minion]` | "Minions" | Механики прислужников |
| `[Buff]` | "Buff" | Механика баффов |
| `[Flask]` | "Flasks" | Механики фласок |
| `[CooldownRecovery]` | "Cooldown Recovery" | Скорость восстановления кулдауна |
| `[ItemRarity]` | "Item Rarity" | Редкость предметов / магическая находка |
| `[Spirit]` | "Spirit" | Ресурс духа |
| `[Presence]` | "Presence" | Механика присутствия |

**Примеры:**
```
+5% to [ElementalDamage|Elemental] [Resistances|Resistances]
    (Id: SevenSekhemasDesc01)
    — "+5% к стихийным сопротивлениям" — обе части кликабельные

{0} Spirit  <<spirit_icon>>  required per [Minion|Minion].
    — "X духа требуется на прислужника"
```

### 8.2 Урон и защита

| Ключ | Пример отображения | Описание |
|------|-------------------|----------|
| `[DamageTypes]` | "Damage Types" | Все типы урона |
| `[Physical]` | "Physical" | Физический урон |
| `[ElementalDamage]` | "Elemental" | Группа стихийного урона |
| `[Defences]` | "Defences" | Общие защитные характеристики |
| `[EnergyShield]` | "Energy Shield" | Энергетический щит |
| `[Evasion]` | "Evasion" | Рейтинг уклонения |
| `[Resistances]` | "Resistances" | Стихийные сопротивления |
| `[UncappedResist]` | "uncapped Resist" | Значения сопротивлений без ограничения |
| `[ESRecharge]` | "Recharge" | Перезарядка энергетического щита |
| `[ArmouredShield]` | "Armoured Shield" | Бронированный щит |

**Примеры:**
```
15% increased Global [Defences|Defences]
    (Id: SevenSekhemasDesc03)
    — "15% увеличенная глобальная защита"

-5% to [ElementalDamage|Elemental] [Resistances|Resistances]
    (Id: SevenSekhemasDesc07)
    — "-5% к стихийным сопротивлениям"
```

### 8.3 Атрибуты

| Ключ | Пример отображения | Описание |
|------|-------------------|----------|
| `[Attributes]` | "Attributes" | Все атрибуты |
| `[Strength]` | "Strength" | Сила |
| `[Dexterity]` | "Dexterity" | Ловкость |
| `[Intelligence]` | "Intelligence" | Интеллект |

### 8.4 Недуги и статус-эффекты

| Ключ | Пример отображения | Описание |
|------|-------------------|----------|
| `[Ailments]` | "Ailments" | Группа статусных недугов |
| `[Freeze]` | "Freeze" | Заморозка |
| `[Electrocute]` | "Electrocute" | Электрошок |
| `[Pinned]` | "Pinned" | Закрепление (обездвиживание) |

### 8.5 Предметы и экипировка

| Ключ | Пример отображения | Описание |
|------|-------------------|----------|
| `[Jewel]` | "Jewels" | Самоцветы (вставляемые в дерево) |
| `[MartialWeapon]` | "Martial Weapon" | Боевое оружие |
| `[SupportGem]` | "Support Gem" | Камень поддержки |
| `[SupportGemCategory]` | (варьируется) | Категории камней поддержки |
| `[SupportGemRequirements]` | (варьируется) | Требования атрибутов камней поддержки |
| `[QuestItem]` | "Quest Item" | Квестовые предметы |
| `[AccountBound]` | "Account Bound" | Привязка предмета к аккаунту |
| `[WeaponSets]` | "Weapon Sets" | Переключение наборов оружия |

**Пример:**
```
Place a <magic>{Magic} or <rare>{Rare} item to salvage Essence from a modifier.
    (Id: AdvancedCraftingBenchInfoIntro)
    — "Поместите магический или редкий предмет для извлечения эссенции из модификатора"
```

### 8.6 Дерево пассивных навыков и прогрессия

| Ключ | Пример отображения | Описание |
|------|-------------------|----------|
| `[SmallPassive]` | "Small Passive" | Малый пассивный навык |
| `[AscendancyPoints]` | "Ascendancy Points" | Очки восхождения |
| `[WeaponSetPassiveSkillPoints]` | (варьируется) | Пассивки, зависящие от набора оружия |
| `[Wells]` | "Wells" | Механика источников |
| `[Adaptation]` | "Adaptation" | Механика адаптации |

### 8.7 Карты и эндгейм

| Ключ | Пример отображения | Описание |
|------|-------------------|----------|
| `[MapBoss]` | "Defeat {boss}" | Задание на босса карты |
| `[MapBossMapDrop]` | (варьируется) | Задание на выпадение карты с босса |
| `[MapOwner]` | "Map owner" | Информация о владельце карты |
| `[DeadlyMapBoss]` | "Deadly Map Boss" | Модификатор смертоносного босса |
| `[RareMonsterMapDrop]` | (варьируется) | Выпадение карты с редкого монстра |
| `[AtlasDifficulty]` | "Atlas Difficulty" | Рейтинг сложности Атласа |
| `[LimitedRespawn]` | "Limited Respawn" | Ограниченное возрождение |
| `[BetterCurrencyMinimumLevel]` | (варьируется) | Минимальный уровень для улучшенной валюты |
| `[CurrencyMaximumItemLevel]` | (варьируется) | Максимальный уровень предмета для валюты |
| `[Abyssalify]` | (варьируется) | Модификатор бездны |

**Примеры:**
```
<<endgame_objective_bullet_point>>[MapBoss| Defeat {0}]
    (Id: EndgameObjectivesBoss)
    — "[маркер] Победить {босс}"

<<endgame_objective_bullet_point>> Map Completed
    (Id: EndgameObjectivesMapComplete)
    — "[маркер] Карта пройдена"
```

### 8.8 Лиговые механики

| Ключ | Пример отображения | Описание |
|------|-------------------|----------|
| `[CoalescedCorruption]` | "Coalesced Corruption" | Механика сгущённой порчи карт |
| `[CorruptedNexus]` | "Nexus of Corruption" | Нексус порчи (эндгейм) |
| `[ContainsHideout]` | "Hideout" | В карте можно захватить убежище |
| `[ContainsUniqueMap]` | "Unique Map" | Карта является уникальной |
| `[ContainsWanderingTrader]` | "Wandering Trader" | В карте есть странствующий торговец |
| `[IncursionCrystal]` | (варьируется) | Временной кристалл вторжения |
| `[IncursionDestabilization]` | "Destabilises" | Дестабилизация комнаты вторжения |
| `[IncursionRestrictedRoom]` | (варьируется) | Закрытая комната вторжения |
| `[TheBurningMonoilth]` | (варьируется) | Событие горящего монолита |
| `[UnstableDesecration]` | (варьируется) | Механика нестабильного осквернения |
| `[VaalSiphoner]` | (варьируется) | Механика ваал-сифонера |
| `[UniqueCulture]` | (варьируется) | Модификатор уникальной культуры |
| `[ShamanOnlyMods]` | (варьируется) | Модификаторы только для шамана |

**Примеры:**
```
Area has [CoalescedCorruption|Coalesced Corruption]
    (Id: EndgameMapContentDescriptionCorrupted)
    — "Область содержит сгущённую порчу"

Area can be claimed as a [ContainsHideout|Hideout] when cleared
    (Id: EndgameMapContentDescriptionHideout)
    — "Область можно забрать как убежище после зачистки"

Area contains a [ContainsWanderingTrader|Wandering Trader]
    (Id: EndgameMapContentDescriptionMerchant)
    — "Область содержит странствующего торговца"

Area is a [ContainsUniqueMap|Unique Map]
    (Id: EndgameMapContentDescriptionUniqueMap)
    — "Область является уникальной картой"

Contains Unique Item: <unique>{{{0}}}
Room [IncursionDestabilization|Destabilises] once complete
    (Id: IncursionPopupRoomContainsUniqueItem)
    — "Содержит уникальный предмет: {X}. Комната дестабилизируется после завершения"
```

---

## Сводная статистика

| Категория | Количество |
|-----------|-----------|
| Простые теги цвета/формата `<tag>` | 44 |
| Инлайн-иконки `<<icon>>` | 43 |
| RGB-значения цвета `<rgb(r,g,b)>` | 16 |
| Именованные цвета `<colour:name>` | 4 |
| Теги размера `<size:N>` | 4 |
| Теги шрифта `<font:'name'>` | 3 |
| Цвет переднего плана `<fg:...>` | 1 |
| Цвет обводки `<outlinecolour:...>` | 1 |
| Визуал предмета `<itemvisual:...>` | 1 |
| Ключи скобочных ссылок `[Key\|Text]` | 69 |
| Условные теги `<if/elif/else>` | 4 |
| **Всего уникальных тегов/идентификаторов** | **190** |


---

[← Home](Home)

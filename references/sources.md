# Первоисточники: на что скилл имеет право ссылаться

Все источники ниже проверены deep research'ем 17.07.2026: первоисточник открыт, прочитан, вербатим зафиксирован. Каждое утверждение атаковали три верификатора, выживало только то, что не смогли опровергнуть двое из трёх.

**Правило использования.** Ссылаться можно только на то, что помечено ✅. Помеченное ⚠️ подавать как «кандидат, содержание не проверено». Помеченное ⛔ не использовать вообще либо только с обязательной оговоркой. Не апгрейдить статус по ходу разговора: если источник заявляет, что модель «даёт справедливый сплит» — это заявление вендора, а не проверенный факт.

---

## ✅ Деммлер — арифметика против 50/50

**Founders' Pie Calculator**, Frank Demmler, Carnegie Mellon, 2009. EN, бесплатно.
- PDF: https://www.cmu.edu/swartz-center-for-entrepreneurship/assets/Connect%20Spring%202017/Frank%20Demmler%20-%20Equity%20Pie/Founders_Pie_Final.pdf
- Рабочий .xls: https://www.cmu.edu/swartz-center-for-entrepreneurship/assets/Connect%20Spring%202017/Frank%20Demmler%20-%20Equity%20Pie/Founders%20Pie%20Calculator%20final.xls

**Механика.** Пять факторов: Idea, Business Plan, Domain Expertise, Commitment & Risk, Responsibilities. Каждому фактору — вес 0–10 под конкретную компанию. Каждый партнёр оценивается 0–10 по каждому фактору. Вес × оценка → сумма по партнёру → доля в процентах.

**Вербатим (использовать дословно):**
> «Rarely should it be split evenly, even though that's what many start-ups do»

> «IT'S ALSO ONE OF THE MOST COMMON MISTAKES FIRST-TIME ENTREPRENEURS MAKE» (капсом на стр. 1, про равное деление)

**Рабочий пример из PDF.** Спинаут с четырьмя фаундерами: веса 7/2/5/7/6, баллы 106/142/53/20 = 321 → **33.0% / 44.2% / 16.5% / 6.2%** вместо «справедливых» 25×4. Операционщик («business guy») обходит изобретателя ровно за счёт Commitment & Risk и Responsibilities. Арифметика перепроверена независимо.

**Оговорка самого автора** — приводить вместе с формулой, иначе это подлог:
> «use this tool for guidance only. Do not depend upon it exclusively»

Деммлер закладывает шаг sanity-check и ручной корректировки. И Мойер (Slicing Pie) критикует все такие калькуляторы за «fatal flaw»: они требуют предсказать будущие вклады. Подавать Деммлера как «текущий best practice» нельзя — 2009 год, и консенсуса в индустрии нет.

**Где применять в скилле:** `04-power-roles.md` § тупик 50/50, `03-economics.md` § три логики доли.

---

## ✅ Slicing Pie — dynamic equity

**Mike Moyer**. EN. Коммерческий вендор.
- https://slicingpie.com/
- https://slicingpie.com/fixed-vs-dynamic-equity/
- https://slicingpie.com/learn-slicing-pie-model/

**Механика.** Доли не фиксируются заранее, а пересчитываются по наблюдаемым событиям и самокорректируются. Считает не только деньги и время, но идеи, связи, помещения, оборудование, расходники.

**Мультипликаторы риска** — самое ценное для расчёта «вклад деньгами vs вклад руками»:
| Вклад | Мультипликатор |
|---|---|
| Кэш | ~2–4x |
| Неоплаченное время | ~2x |
| Оборудование / IP | ~1x |

Логика: невозмещённый вклад рискованнее возмещённого, поэтому весит больше.

**Вербатим:**
> «The Slicing Pie model is based on observable events and self-adjusts to stay fair no matter what changes over time»

> «Slicing Pie can be used as the vesting mechanism as opposed to time-based vesting or milestone-based vesting»

**Граница проверки — важно.** Проверено, что модель *заявляет* и *из чего состоит*. НЕ проверено, что она «работает» или «даёт справедливый сплит» — у практиков и юристов есть содержательные возражения. Формулировать только как «модель заявляет / позиционируется».

**Где применять:** `02-assets-leverage.md` § конвертация вклада в долю.

---

## ✅ Recovery Logic — механика выхода

**Курс Slicing Pie**, $75, автор Mike Moyer. EN.
- https://slicingpie.com/complete-slicing-pie-course/
- https://slicingpie.com/slices-that-can-survive-separation/
- https://slicingpie.com/how-to-fire-a-cofounder/

**Механика.** Определяет долю уходящего партнёра, спроектирована так, чтобы избежать **ненужных выкупов доли** — они бьют по кэшу. Разводит четыре сценария по признаку «кто виноват»:

| Сценарий | Что с долей |
|---|---|
| Уволен за дело (for cause) | Теряет slices и права на будущий equity |
| Ушёл сам без причины | Теряет slices |
| Уволен без причины | Сохраняет |
| Ушёл по причине (with cause) | Сохраняет |

Внутри курса — спредшиты, шаблоны, сертификат. Recovery Logic задокументирована отдельно от продающей страницы — это не рекламная вывеска.

> «Only $75… cheaper than the average hourly rate for a lawyer!»

**Где применять:** `06-exit-prenup.md` § механизмы выхода.

---

## ✅ Rocket Fuel — Visionary / Integrator

**Gino Wickman + Mark C. Winters**. EN.
- https://rocketfueluniversity.com/
- Доказательство официальности: https://www.prnewswire.com/news-releases/eos-worldwide-acquires-rocket-fuel-301327023.html

**Механика.** Партнёрство делится не только долями, но и **ролями**. Visionary даёт «energy, vision, and creativity», Integrator — «clarity, accountability, execution». Прямой аргумент против партнёрства двух визионеров.

**Вербатим (с rocketfueluniversity.com):**
> «Visionaries are the spark of the business. They're the passionate idea generators, relationship builders, and forward-thinkers who bring energy, vision, and creativity»

Официальность подтверждена не сайтом, а сделкой M&A: EOS Worldwide купила Rocket Fuel 07.07.2021, запущены EOS Integrator Community и EOS Integrator Certification.

**⛔ Не ссылаться** на `eosworldwide.com/rocket-fuel-book` как на первоисточник определения ролей — верификаторы это убили (1-2 и 0-3). Тезис «Visionary без Integrator не добьётся успеха» тоже убит (0-3) — как утверждение первоисточника не проходит. Сама книга не проверялась.

**Где применять:** `04-power-roles.md` § роли и пересечения.

---

## ✅ Cooley GO — реальные документы под вестинг

EN, юрисдикция US/Delaware, бесплатно.
- https://www.cooleygo.com/documents/
- https://www.cooleygo.com/founder-basics-founders-stock/

**Что даёт.** Генератор Incorporation Package (Delaware) выдаёт живые документы: Restricted Stock Purchase Agreement, а при наличии вестинга автоматически добавляет форму **Section 83(b) election**, **Joint Escrow Instructions** и **Stock Assignment Separate From Certificate**. Дефолт генератора — классический **1-year cliff 25% + 1/48 помесячно**. Найден реальный артефакт генератора, это не самоописание фирмы.

Escrow-документы существуют именно затем, чтобы компания могла выкупить невестированные акции, если фаундер уходит.

### ✅ Отрицательный результат — экономит время

В каталоге Cooley GO **НЕТ**: partnership agreement, LLC operating agreement, joint venture agreement, отдельного co-founder agreement. Скоуп — только Delaware/Nevada C-corp инкорпорация, NDA, advisor/consulting/employment, финансирование.

**Вывод:** под partnership / JV / revenue share сюда идти бессмысленно. Не отправлять туда пользователя за этими конструкциями.

**Где применять:** `03-economics.md` § вестинг и клифф.

---

## ✅ YC Co-Founder Matching — формирование партнёрства

- https://www.startupschool.org/
- https://www.ycombinator.com/cofounder-matching

Закрывает не equity-механику, а *формирование* партнёрства. «Over 100,000 matches made», бесплатно, без equity. Профиль не публичный. Лимит 15 инвайтов в неделю. В FAQ — практика оценки партнёра до коммита.

**⛔ Убито верификаторами (1-2):** «YC рекомендует пробный период 2–4 недели» — как официальная рекомендация YC не подтверждается. Не приписывать это YC.

---

## ✅ Рынок обучения партнёрству пустой

Проверено 3-0: **ни один академический / exec-курс не покрывает личное партнёрство фаундеров.**

- **Coursera «Corporate Strategy»** (UIUC Gies, Mahoney/Somaya) — corporate scope, вертикальная интеграция, диверсификация, strategic alliances. Релевантен только формату «JV / альянс между юрлицами». https://www.coursera.org/learn/corporate-strategy
- **HBS «Changing the Game»** — $16 000, кампус в Бостоне. Адресован executives, работающим со strategic alliances, но это **общий курс переговоров**, а не курс проектирования партнёрств. https://www.exed.hbs.edu/changing-game-negotiation-competitive-decision-making

Это само по себе рыночный сигнал: ремеслу партнёрства системно не учат нигде.

---

## ⛔ КРАСНЫЙ ФЛАГ: цифра, которую нельзя цитировать

**«13% стартапов гибнут из-за конфликта партнёров»**

Цифра живёт **только в архивной редакции CB Insights 2014 года** (n=101 post-mortem, 12-е место из 20):
- Архивный PDF (тот самый): https://s3-us-west-2.amazonaws.com/cbi-content/research-reports/The-20-Reasons-Startups-Fail.pdf

CB Insights **молча перезаписал тот же публичный URL**. В актуальной редакции от 05.03.2026 выборка — 431 компания, и фактора партнёрских конфликтов **нет вообще**: список содержит ровно 4 причины.

**Правило:** цитировать 13% можно только с датировкой «CB Insights, 2014, выборка 101 post-mortem». Ссылка на живой URL `/research/report/startup-failure-reasons-top/` как на источник этой цифры — подстава, которую вскроет любой перешедший.

**Более крепкая замена** для эмпирики по равным сплитам: Hellmann & Wasserman, NBER w16922 — https://www.nber.org/papers/w16922 (⚠️ содержание не проверено).

### ✅ Что из CB Insights использовать можно

Нарратив «партнёрский развод убивает компанию» — раздел #12, вербатим:
> «Discord with a cofounder was a fatal issue for startup post-mortem companies. But acrimony isn't limited to the founding team, and when things go bad with an investor, it can get ugly pretty quickly»

Кейс ArsDigita: инвесторы (General Atlantic, Greylock) и CEO за год потратили $20 млн, чтобы вернуться к прежней выручке основателя.

**Ценность не в цифре, а в наблюдении:** вражда не ограничивается основательской командой — конфликт с инвестором рушит компанию так же.

---

## ⚠️ Кандидаты — содержание НЕ проверено

Ссылки рабочие, но никто не открывал и не подтверждал содержание. Подавать только как «стоит посмотреть», без пересказа содержания.

**Книги:**
- Noam Wasserman «The Founder's Dilemmas» — https://press.princeton.edu/books/paperback/9780691158303/the-founders-dilemmas
- Его же «Splitting the Pie» — https://www.noamwasserman.com/splitting-the-pie-founding-team-equity-splits/
- David Gage «The Partnership Charter» — https://www.amazon.com/Partnership-Charter-Start-Right-Business/dp/0738208981 (вероятный первоисточник по buy-sell и shotgun)
- Walker Deibel «Buy Then Build» — https://buythenbuild.com/

**Механики:**
- Shotgun clause / «техасская перестрелка» — https://en.wikipedia.org/wiki/Shotgun_clause (точка входа, не более)
- HBR «Launching a World-Class Joint Venture» (2004) — https://hbr.org/2004/02/launching-a-world-class-joint-venture

**Юридические формы:**
- Orrick Tech Studio — https://www.orrick.com/en/tech-studio/forms — заявлено 50+ форм без регистрации, страница жива, но тело форм рендерится JS, скачать не удалось. Кандидат на закрытие дыры Cooley GO.

**Русскоязычные** (ни одно RU-утверждение не дошло до проверки — неизвестно, провал поиска или пустой рынок):
- «Бизнес-партнёрство: как профессионально владеть компанией совместно» — https://eksmo.ru/book/biznes-partnerstvo-kak-professionalno-vladet-kompaniey-sovmestno-ITD1394732/
- «Партнёрское соглашение», Альпина — https://alpinabook.ru/catalog/book-partnerskoe-soglashenie/

**Форматы без единого проверенного источника** — если пользователь спрашивает, честно говорить «авторитетного источника не нашёл»: revenue share вместо долей, партнёрство через опционы, earn-in, silent partner, roll-up, операционщик+капитал, acceleration (single/double trigger).

---

## Главный вывод research'а

Три модели дележа **конкурируют, а не дополняют** друг друга:

1. **Статичный взвешенный** (Деммлер) — считаешь один раз на старте. Критика: требует предсказать будущие вклады.
2. **Динамический** (Slicing Pie) — пересчитывается по факту. Цена — сложность и необходимость вести учёт.
3. **YC** — третья, противоположная позиция: близко к равному, но с вестингом.

**Консенсуса в индустрии нет.** Не подавать ни одну модель как «правильную».

Единственное, в чём сходятся все три: **доля без вестинга и без механики выхода — это не сделка, а заготовка для суда.**

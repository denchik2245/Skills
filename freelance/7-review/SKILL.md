---
name: 7-review
description: Недельный разбор откликов на Kwork и FL.ru. Берёт из VK-бота FreelanceBot отклики, отмеченные кнопкой «Откликнулся», сверяет их со страницами «Мои отклики» обеих бирж (прочитан, написал ли заказчик, кандидат, заказ, отказ, моя цена и срок, концепция, число откликов), записывает итоги в трекер бота и отправляет недельную сводку в VK. Используй, когда пользователь просит «пройтись по откликам», «разобрать отклики за неделю», «посмотреть, к чему привели отклики», «обновить трекер», «недельный разбор», «сводку по откликам».
---

# Недельный разбор откликов

Пользователь за неделю только нажимает «Откликнулся» на карточках бота. Всё остальное делаешь ты: снимаешь статусы с бирж, записываешь в трекер, отправляешь сводку и коротко пересказываешь выводы.

## Где что лежит

- Бот: код `~/Work/FreelanceBot`, работает на VPS Time-Host `root@170.168.125.35`, ключ `~/.ssh/freelance_bot_reg_ru`, проект `/opt/freelance-bot`, сервис Compose `bot`.
- Команда трекера на сервере: `ssh -i ~/.ssh/freelance_bot_reg_ru root@170.168.125.35 'cd /opt/freelance-bot && docker compose exec -T bot python -m freelance_bot.tracker <команда>'`.
  - `export --days 10` — JSON: отклики за период и все незакрытые за 45 дней;
  - `apply -` — итоги сверки JSON-ом через stdin;
  - `digest --send` — сводка в VK (воскресная автоматическая после этого не продублируется).
- Kwork: https://kwork.ru/offers — «Мои отклики», 12 на страницу, `?page=2` и дальше. Kwork банит за частые запросы: только `navigate` по одной странице с паузой, никаких `fetch` в цикле, не больше 5–6 страниц за разбор.
- FL.ru: https://www.fl.ru/projects/my-offers/ — список отдаёт `/api/projects/my-offers/?filter=all&limit=15&offset=N`. FL не банит, можно читать API через `fetch` со страницы.
- Обе биржи открывать во встроенном браузере: там пользователь уже вошёл.

## Что учитывать

- Трекер ведётся с 01.11.2026. Более ранние отклики удалены по решению пользователя, назад не добавлять.
- Все настоящие отклики на Kwork есть в «Мои отклики». Если запись трекера на Kwork там не нашлась, спроси пользователя, а не закрывай её молча: возможно, кнопку нажали без отклика.
- Отклики на собственные тестовые проекты пользователя (как FL 5525034 для разбора конкурентов) не добавлять.
- Записям, созданным при разборе, уровень не считается (в сводке «?»), если проекта нет в каталоге бота.

## Порядок

1. **Выгрузить трекер:** `export --days 10`. Запомни `last_review`: всё, что отправлено после него, нужно сверить.
2. **Kwork.** Открой https://kwork.ru/offers и, если нужно, следующие страницы, пока не дойдёшь до откликов старше прошлого разбора. На каждой странице данные лежат в `window.stateData.offers` (и `window.stateData.wantsOrderData`). Сними их одним выражением:

   ```js
   const sd = window.stateData;
   sd.offers.map(o => ({
     url: `https://kwork.ru/projects/${o.wantId}/view`,
     title: o.want.name,
     buyer: (o.want.wantUserGetProfileUrl || '').split('/').pop(),
     viewed: o.readStatus === '1',
     my_price: Math.round(+o.order?.price || 0) || null,
     my_days: o.order?.duration ? Math.round(o.order.duration / 86400) : null,
     concept: /denchik2245\.github\.io|concepts/.test(o.comment || ''),
     offers_at_response: o.want.kwork_count,
     offer_status: o.status,
     want_status: o.want.status,
     hint: o.want.altStatusHint?.title,
     orders_by_buyer: o.want.wantGetSumOrderCount,
     me_worker: !!(sd.wantsOrderData[o.wantId] || {}).isUserOrderWorker,
   }))
   ```

   Итог по Kwork:
   - `me_worker` → `outcome: "ordered"`, `order_amount` = моя цена, если пользователь не назвал другую;
   - проект закрыт или в архиве, заказ у покупателя есть, но не у меня → `"chose_other"`;
   - закрыт или в архиве без заказов → `"closed"`;
   - «Сбор предложений», «Выбрать исполнителя», «На паузе» → итога пока нет, `outcome` не передавай.
   `offers_at_response` здесь — текущее число откликов, а не на момент моего. Передавай его, только если в выгрузке трекера нет `offers_at_notice`.
3. **Ответил ли заказчик на Kwork.** Открой https://kwork.ru/inbox одной страницей и найди диалоги с логинами покупателей из шага 2, начатые после отклика. Есть диалог → `replied: true`.
4. **FL.** Открой https://www.fl.ru/projects/my-offers/ и прочитай API постранично (`offset` += 15), пока `project.published_at` не станет старше прошлого разбора. Поля: `status.code`, `new_messages_count`, `project.id`, `project.name`, `project.offers_count`, `project.is_closed`. Сопоставление:
   - `sent` → `viewed: false`; `viewed` → `viewed: true`;
   - `candidate` → `shortlisted: true`;
   - `executor` → `outcome: "ordered"`;
   - `refused` → `outcome: "refused"`;
   - `frl_refused` (отказался я) → `outcome: "closed"`, `note: "отказался сам"`;
   - `project.is_closed` без меня в исполнителях → `outcome: "chose_other"`;
   - `new_messages_count > 0` или переписка в проекте → `replied: true`.
   Цену и срок на FL API не отдаёт. Открывай страницу проекта (`#freelancer_6948662` — мой ответ) только для откликов уровня А или если без цены нельзя.
5. **Собрать JSON** — список объектов, по одному на отклик. Ключ записи — `url` проекта (или `project_key` из выгрузки). Передавай только то, что точно знаешь; неизвестное не передавай вовсе, `null` стирает значение. Отклики, которых нет в выгрузке (кнопку не нажали), тоже добавляй с `source`, `title`, `url` — бот создаст запись. Пример:

   ```json
   [
     {"url": "https://kwork.ru/projects/3273595/view", "viewed": false, "my_price": 25000, "my_days": 7, "concept": false},
     {"url": "https://www.fl.ru/projects/5529178/x.html", "viewed": true, "shortlisted": true},
     {"source": "Kwork", "title": "Лендинг для студии", "url": "https://kwork.ru/projects/3270000/view", "viewed": true, "replied": true, "outcome": "ordered", "order_amount": 20000}
   ]
   ```

   Допустимые поля: `viewed`, `replied`, `shortlisted`, `concept` (true/false), `outcome` (`ordered`, `chose_other`, `refused`, `closed`), `my_price`, `my_days`, `offers_at_response`, `order_amount`, `responded_at`, `title`, `note`.
6. **Записать:** сохрани JSON в scratchpad и передай через stdin: `ssh … 'cd /opt/freelance-bot && docker compose exec -T bot python -m freelance_bot.tracker apply -' < file.json`. Если пришла ошибка валидации, поправь запись и повтори.
7. **Сводка:** `digest --send`. Она уходит в VK и печатается в терминал.
8. **Ответ пользователю** (по-русски, коротко):
   - сколько откликов за неделю и на каких биржах, сколько прочитано, ответов, кандидатов, заказов;
   - что видно по уровням А/Б/В, концепциям, скорости и числу откликов у проекта, с оговоркой про маленькую выборку;
   - кому стоит напомнить о себе: диалоги без итога 3+ дня;
   - отклики, которые нашлись на биржах без нажатой кнопки: значит, кнопку забыли нажать.
9. **CAREER.md:** если появились заказы или заметные сдвиги в цифрах, обнови раздел и журнал изменений в `~/Work/Freelance/CAREER.md`.

## Чего не делать

- Не писать заказчикам, не нажимать ничего на биржах (отзывы, «Мое предложение», отказы): разбор только читает.
- Не открывать страницы Kwork пачкой и не делать `fetch` к Kwork.
- Не выдумывать статусы: нет данных — нет поля.

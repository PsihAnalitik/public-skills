# Хорошие примеры тестов

Учебный домен — модуль `period_resolver.py`: `resolve_period(text, today) ->
PeriodResult` парсит русскоязычные периоды («вчера», «прошлая неделя»,
«с 1 по 5 июля») в пару дат. ERRORS-контракт: `UNKNOWN_PERIOD` (текст не
распознан), `INVALID_RANGE` (конец раньше начала). Для примеров полноты
добавлены соседи по модулю: `probe_result(text) -> ProbeResult` (детекция
пустого результата в тексте вида «N строк») и `normalize_phrase(text) -> str`
(канонизация фразы периода). Не является текущей задачей; показывает ФОРМУ.
Измерения U1–U6 и severity — [методология](../review-rubric.md); таксономия краевых —
[edge-cases.md](../edge-cases.md); дефекты — [bad.md](bad.md); приёмы —
[practices.md](practices.md).

## Ассерт на поведение, конкретные значения (U3)

```python
def test_last_week_is_calendar_week() -> None:
    # «прошлая неделя» = календарная (пн–вс), не скользящие 7 дней.
    res = resolve_period("прошлая неделя", today=date(2026, 7, 8))  # среда
    assert res.start == date(2026, 6, 29) and res.end == date(2026, 7, 5)
```

Почему это хорошо: ассерт фиксирует точные даты, а не `res.start < res.end`;
семантическое решение (календарная vs скользящая) закреплено значением —
регресс этой договорённости упадёт именно здесь.

## Каждый error-path из ERRORS достижим тестом (U2)

```python
def test_unknown_period_error() -> None:
    res = resolve_period("в эпоху динозавров", today=_TODAY)
    assert res.error == "UNKNOWN_PERIOD" and res.start is None

def test_inverted_range_error() -> None:
    res = resolve_period("с 5 по 1 июля", today=_TODAY)
    assert res.error == "INVALID_RANGE"
```

Почему это хорошо: по одному тесту на каждую ошибку контракта; ассерт — на
конкретный код ошибки, не на «что-то пошло не так»; заодно зафиксировано,
что при ошибке данные не возвращаются (`start is None`).

## Краевые по границам, детерминизм через шов (U4, U5)

```python
def test_yesterday_across_year_boundary() -> None:
    # Граница года — классический off-by-one.
    res = resolve_period("вчера", today=date(2026, 1, 1))
    assert res.start == res.end == date(2025, 12, 31)
```

Почему это хорошо: `today` — параметр функции (шов), тест не зависит от
реальных часов и не флачит в новогоднюю ночь; краевое значение выбрано на
границе (смена года), а не «красивая» дата из середины месяца.

## Пустота и её двойники — по одному тесту на исход (U4, класс 1 таксономии)

```python
def test_zero_rows_is_empty() -> None:
    assert probe_result("Результат запроса: 0 строк").is_empty is True

def test_row_count_ending_in_zero_is_not_empty() -> None:
    # Прод-класс: «0 строк» — подстрока «20 строк»; нужна граница слова.
    assert probe_result("Результат запроса: 20 строк").is_empty is False

def test_unavailable_source_is_not_empty_result() -> None:
    # «пусто» ≠ «источник недоступен»: разные исходы — разные поля.
    res = probe_result("источник недоступен: connect timeout")
    assert res.is_empty is False and res.unavailable is True
```

Почему это хорошо: три исхода («0 строк» / «не 0» / «недоступно») разведены
по отдельным тестам с точным ассертом каждого поля; кейс «кратное 10»
целится ровно в известный механизм бага (подстрока без границы слова), а не
в случайное число.

## Свойство вместо перечисления кейсов (U4, идемпотентность и порядок)

```python
def test_normalize_phrase_is_idempotent() -> None:
    for text in ["ПРОШЛАЯ  неделя", " вчера", "с 1 по 5 июля"]:
        once = normalize_phrase(text)
        assert normalize_phrase(once) == once   # f(f(x)) == f(x)

def test_glossary_match_is_order_invariant() -> None:
    hits_fwd = match_glossary(["метро", "самокаты"], _VOCAB)
    hits_rev = match_glossary(["самокаты", "метро"], _VOCAB)
    assert hits_fwd == hits_rev                 # перестановка входа не меняет результат
```

Почему это хорошо: одно свойство закрывает целый класс входов —
идемпотентность ловит «двойную нормализацию» (класс двойных подстановок/
дедупа), порядко-инвариантность ловит зависимость от порядка set/dict
(класс PYTHONHASHSEED, недетерминизм между процессами). Без property-
библиотеки: свойство проверяется на 3–5 репрезентативных входах.

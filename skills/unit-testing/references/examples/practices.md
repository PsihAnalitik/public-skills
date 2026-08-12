# Приёмы: meant / not_meant

Приёмы поверх базовой [методологии](../review-rubric.md). Учебный домен — тот же
`period_resolver.py` из [good.md](good.md) и агентный контур вокруг него.
p0-похвала при ревью уместна, когда приём применён; отсутствие приёма само
по себе НЕ дефект. У каждого приёма два блока: <meant> — корректная форма;
<not_meant> — имитация, которая выглядит как приём, но ломает его механизм.

## Приём 1 — тест-репродьюсер бага до фикса (red → green)

Фикс бага начинается с теста, падающего на текущем коде; фикс делает его
зелёным. Тест навсегда фиксирует сценарий регресса со ссылкой на задачу.

```python
<meant>
def test_quarter_offset_not_collapsed_to_year() -> None:
    # ISSUE-70: «квартал назад» молча схлопывался в «год назад».
    res = resolve_period("квартал назад", today=date(2026, 7, 8))
    assert res.start == date(2026, 4, 1)   # НЕ 2025-07-01
</meant>
```

```python
<not_meant>
# тест написан ПОСЛЕ фикса под новое поведение, на старом коде не падал —
# что именно он защищает, неизвестно; ссылки на задачу нет
def test_quarter_ok() -> None:
    assert resolve_period("квартал назад", today=_TODAY) is not None
</not_meant>
```

## Приём 2 — xfail как документированный репродьюсер

Живой ещё-не-починенный баг оформляется xfail с причиной-ссылкой на TSK;
недетерминированное поведение — `strict=False`. XPASS после фикса — сигнал
повысить до позитивного гарда.

```python
<meant>
@pytest.mark.xfail(reason="ISSUE-84: дрейф копий resolve-логики, фикс в работе",
                   strict=True)
def test_appg_dates_match_calendar() -> None: ...
</meant>
```

```python
<not_meant>
@pytest.mark.skip(reason="падает")          # почему падает и когда вернуть — потеряно
def test_appg_dates_match_calendar() -> None: ...
</not_meant>
```

## Приём 3 — шов для недетерминизма вместо патча внутренностей

Время/random/окружение входят параметром (или инжектируемой фабрикой) — тест
передаёт фиксированное значение через публичный вход.

```python
<meant>
res = resolve_period("вчера", today=date(2026, 1, 1))   # today — параметр API
</meant>
```

```python
<not_meant>
mocker.patch("period_resolver.datetime")                 # патч модульной глобали:
# тест знает внутреннее имя; рефакторинг импорта ломает тест без регресса поведения
</not_meant>
```

## Приём 4 — параметризация с ожидаемым значением на кейс

Матрица однотипных сценариев — через `pytest.mark.parametrize`, у каждого
кейса СВОЁ ожидаемое значение; падение называет кейс.

```python
<meant>
@pytest.mark.parametrize("text, start, end", [
    ("вчера",          date(2026, 7, 7),  date(2026, 7, 7)),
    ("прошлая неделя", date(2026, 6, 29), date(2026, 7, 5)),
])
def test_period_phrases(text, start, end) -> None:
    res = resolve_period(text, today=date(2026, 7, 8))
    assert (res.start, res.end) == (start, end)
</meant>
```

```python
<not_meant>
@pytest.mark.parametrize("text", _ALL_37_PERIOD_PHRASES)   # параметризована только
def test_period_phrases(text) -> None:                     # ФРАЗА, ожидание общее
    assert resolve_period(text, today=_TODAY) is not None  # на всех — непустота
</not_meant>
```

## Приём 5 — негативный вход у каждого парсера/валидатора/гейта

Код, разбирающий внешний вход, тестируется мусором: нераспознаваемый текст,
неожиданный тип, обрезанный/битый формат — ассерт на КОНКРЕТНЫЙ код ошибки.

```python
<meant>
@pytest.mark.parametrize("garbage", ["", "   ", "с 5 по", "07-35-2026"])
def test_garbage_input_is_unknown_period(garbage) -> None:
    assert resolve_period(garbage, today=_TODAY).error == "UNKNOWN_PERIOD"
</meant>
```

```python
<not_meant>
def test_garbage_input() -> None:
    with pytest.raises(Exception):          # любой сбой (хоть TypeError из бага)
        resolve_period(None, today=_TODAY)  # засчитывается как «обработали»
</not_meant>
```

## Приём 6 — юнит-изоляция от инфраструктуры (LLM/БД/сеть)

Unit-тест не выходит из процесса: внешняя модель — стаб (переключатель режима в
конфиге проекта), БД/HTTP — фейк с фиксированными данными. Живая интеграция — контур
golden/e2e, не unit.

```python
<meant>
def test_classifier_routing(monkeypatch) -> None:
    monkeypatch.setenv("MODE", "TEST")      # стаб модели из conftest
    ...
</meant>
```

```python
<not_meant>
def test_classifier_routing_live() -> None:
    answer = call_real_llm(prompt)          # сеть в unit-контуре: флаки, креды,
    assert "sql" in answer                  # 30 секунд на тест
</not_meant>
```

## Приём 7 — свойство функции вместо перечня кейсов

Для нормализаторов/парсеров/рендереров сформулируй свойство (иерархия силы:
не-падает → инвариант → идемпотентность → round-trip) и проверь его на 3–5
репрезентативных входах — [таксономия](../edge-cases.md), финальный раздел.

```python
<meant>
def test_render_parse_roundtrip() -> None:
    for period in [_ONE_DAY, _CALENDAR_WEEK, _CROSS_YEAR]:
        assert parse_period(render_period(period)) == period   # parse ∘ render = id
</meant>
```

```python
<not_meant>
def test_roundtrip() -> None:
    # «модельное» сравнение с ТОЙ ЖЕ реализацией: копия кода как оракул —
    # тавтология уровня свойства, любое общее искажение проходит
    assert parse_period(x) == _my_reference_parse_period_copy(x)
</not_meant>
```

## Приём 8 — таблица двойников пустоты

У функции, принимающей «возможно пустой» вход: отдельный кейс на КАЖДЫЙ вид
пустоты ("" / None / [] / строка пробелов / «0 строк»-текст) с ассертом
конкретного исхода — они разные по контракту чаще, чем кажется
(класс 1 [таксономии](../edge-cases.md)).

```python
<meant>
@pytest.mark.parametrize("raw, expected", [
    ("",                 Outcome.NO_INPUT),
    (None,               Outcome.NO_INPUT),
    ("Результат: 0 строк",  Outcome.EMPTY_RESULT),
    ("Результат: 20 строк", Outcome.HAS_DATA),      # анти-кейс подстроки
    ("connect timeout",     Outcome.UNAVAILABLE),   # пусто ≠ недоступно
])
def test_emptiness_kinds(raw, expected) -> None:
    assert classify_result(raw) is expected
</meant>
```

```python
<not_meant>
def test_empty_ok() -> None:
    assert not classify_result("")      # один falsy-ассерт склеивает все исходы
</not_meant>
```

## Приём 9 — сабпроцесс для кода, которому нужен env до импорта

Скрипт или CLI, читающий env при импорте пакета (профиль конфига, режим), в
pytest-процессе не изолируешь — конфиг уже импортирован на коллекции.
Гоняй сабпроцессом; бонус — детерминизм проверяется кросс-процессно
(PYTHONHASHSEED).

```python
<meant>
proc = subprocess.run([sys.executable, str(SCRIPT), "--out-dir", str(tmp_path)],
                      capture_output=True, text=True, timeout=180)
rows = json.loads(proc.stdout)
</meant>
```

```python
<not_meant>
def test_dumper(monkeypatch) -> None:
    monkeypatch.setenv("APP_PROFILE", "prod")   # env выставлен ПОСЛЕ того,
    import scripts.dump_report as d             # как conftest уже импортировал
    d.main([])                                  # конфиг — значения заморожены
</not_meant>
```

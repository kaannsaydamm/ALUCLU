# ALUCLU

**Adaptive Layered Unified Context with Learned Updates**

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.es.md">Español</a> ·
  <strong>Русский</strong> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

[ALUCLU](https://github.com/kaannsaydamm/ALUCLU) — разработанная Kaan Kadir
Aluçlu исследовательская архитектура типа decoder-only, которая объединяет в одном
обучаемом блоке четыре различных режима физической памяти, вместо того чтобы
сводить обработку длинных потоков к единственному механизму памяти.

> Структурируй контекст по слоям, ограничивай память, измеряй качество воспроизведения.

## Архитектура

```mermaid
flowchart LR
    X["RMSNorm(x)"] --> G["Gated Delta Rule-2<br/>плотное фиксированное рекуррентное состояние"]
    X --> L["Точное локальное внимание<br/>последние W токенов"]
    X --> C["Точный кэш остаточной неожиданности<br/>Cx наибольших остатков записи"]
    X --> E["Эпизодические капсулы<br/>точные активные + низкоранговый архив"]
    G --> S["потокеновое выпуклое объединение"]
    L --> S
    C --> S
    E --> S
    S --> R["остаточная связь + SwiGLU"]
```

- `GatedDeltaRule2` поддерживает в каждом слое память быстрых весов
  фиксированного размера.
- `BoundedLocalAttention` применяет полное каузальное softmax-внимание в
  пределах настроенного окна последних токенов.
- `ResidualSurpriseCache` сохраняет в виде точных KV-пар с фиксированной
  ёмкостью те токены, для которых рекуррентное обновление имеет большой остаток
  записи.
- `BoundedEpisodicMemory` хранит недавние сегменты в виде точных факторов, а
  более старые — в виде капсул ограниченного ранга, полученных с помощью экономичного
  QR-разложения и SVD малого ядра.
- Выходы путей памяти после отдельных слоёв RMSNorm объединяются с помощью
  положительных, обучаемых для каждого токена коэффициентов, сумма которых
  равна единице.

Этот репозиторий содержит переносимую token-recurrent эталонную реализацию для
проверки корректности. Он не заявляет о наличии объединённого GPU-ядра, обученной большой
модели или мирового рекорда.

## Результаты v0.1

Единственная задача, на которой обучалась модель в этой версии, намеренно проста. Модель с 14 288
параметрами достигла 90,4 % правильных ответов в небольшом диагностическом тесте
ALUCLU на запоминание; случайный выбор из четырёх значений даёт 25 %. Это один
seed без модели для сравнения. Результат показывает, что архитектура способна
обучаться, но ничего не говорит о ёмкости на длинных контекстах.

На одном потоке CPU модель с 363 385 параметрами декодировала 144 токена в секунду
(медиана). Исходные записи находятся в [`results/`](results/).

## Установка

Требуется Python 3.10 или новее.

Windows (PowerShell):

```powershell
git clone https://github.com/kaannsaydamm/ALUCLU.git
cd ALUCLU
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[test]"
```

Linux и macOS:

```bash
git clone https://github.com/kaannsaydamm/ALUCLU.git
cd ALUCLU
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[test]"
```

## Минимальный пример

```python
import torch

from aluclu import AlucluLanguageModel, build_research_config

config = build_research_config(
    d_model=64,
    n_layers=4,
    local_window=64,
    segment_size=16,
    live_segments=16,
    archive_slots=4,
    archive_segments_per_slot=4,
    archive_rank=8,
    exact_cache_capacity=64,
)
model = AlucluLanguageModel(vocab_size=8192, config=config).eval()

state = None
token = torch.tensor([7])
logits, state = model.step(token, state)
```

`state` передаётся явно и не сбрасывается без уведомления между вызовами. Если
граф вычислений не требуется сохранять между фрагментами обучения, следует
использовать `model.detach_state(state)`.

## Проверка

Полная проверка переносимой версии:

```bash
python scripts/validate_release.py
```

Отдельные проверки:

```bash
python -m pytest
aluclu-train-mqar --steps 200
aluclu-train-zoology-mqar --input-seq-len 64 --num-kv-pairs 4
aluclu-benchmark --torch-threads 1
```

При работе с checkout исходного кода для тех же команд также доступны
обёртки `scripts/*.py`.

`benchmark_stream.py` генерирует случайные токены вне измеряемого временного
окна и измеряет prefill отдельно от рекуррентного декодирования. Результат
действителен только для оборудования, числовой точности, модели и эталонной
реализации, на которых он был получен.

## Два протокола MQAR

- `generate_mqar_batch`: небольшой диагностический next-token-протокол ALUCLU.
- `generate_zoology_mqar_batch`: целевая семантика исторического генератора
  Zoology ICLR-2024, выровненная по позиции запроса. На этом пути дополнительный
  next-token shift не применяется; используется `zoology_mqar_loss`.

`src/aluclu/protocols/zoology_iclr24_raw.json` без сокрытия фиксирует
несоответствие Based «4 слоя/2 конфигурации» в историческом теге.
`src/aluclu/protocols/zoology_iclr24_repaired_v1.json` определяет минимальное
исполняемое исправление под отдельным идентификатором протокола.

## Физический предел

Настраиваемая верхняя граница временного горизонта эпизодической памяти:

```text
T_retained = segment_size * (1 + live_segments + archive_slots * archive_segments_per_slot)
```

Независимо от этого возрастного горизонта точный кэш, отбираемый по остаточной
неожиданности, может хранить `capacity` записей с наивысшим приоритетом, но его
ёмкость всё равно конечна. При конечной числовой точности и фиксированном
физическом состоянии невозможно хранить и безошибочно извлекать неограниченное
число независимых пар ключ–значение. ALUCLU не скрывает это ограничение, а явно
представляет в API бюджеты окна, кэша, ранга и архива.

## Документация

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) (на турецком): уравнения, стоимость состояния и вычислений, журнал
  ошибок, каузальность и режимы отказа.
- [`docs/RESEARCH_REPORT_TR.md`](docs/RESEARCH_REPORT_TR.md) (на турецком): литература за 2026 год, альтернативы, план
  бенчмарков и абляций.
- [`docs/EXECUTION_PLAN_TR.md`](docs/EXECUTION_PLAN_TR.md) (на турецком): пройденные этапы проверки, порядок
  масштабирования и разработки вычислительных ядер, а также критерии остановки.
- [`docs/BRAND.md`](docs/BRAND.md) (на турецком): наименование ALUCLU, техническое сообщение и формат
  цитирования.
- [`paper/ALUCLU_paper.pdf`](paper/ALUCLU_paper.pdf): скомпилированная 47-страничная техническая статья;
  исходный LaTeX и библиография находятся в `paper/`.
- [`CHANGELOG.md`](CHANGELOG.md) (на турецком): изменения версий.

## Лицензия и цитирование

Код распространяется по [лицензии MIT](LICENSE). Рекомендуемая форма
цитирования:

> ALUCLU Memory Architecture, Kaan Kadir Aluçlu, 2026.

Машиночитаемая запись находится в [`CITATION.cff`](CITATION.cff).

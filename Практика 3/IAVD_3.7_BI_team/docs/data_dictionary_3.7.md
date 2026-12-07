# Словарь данных практики 3.7: 15 parquet-файлов

Данные учебные (условные). Модель `lgbm_gate1__v001`, порог 0,019259.
Словарь описывает физические поля parquet; в Qlik часть имен переименована (см. § «Имена в Qlik»).

## Сводка таблиц

| Файл | Таблица Qlik | Строк | Полей | Грануляция | Назначение |
|---|---|---:|---:|---|---|
| `dim_calendar.parquet` | `DIM_Calendar` | 588 | 18 | одна дата | Календарь для осей и окон 7/30/90/180 дней. |
| `dim_cards.parquet` | `DIM_Cards` | 259 218 | 20 | одна карточка SOC | Карточки, метки, вердикты, наборы команд и длины полей. |
| `dim_dateframe.parquet` | `DIM_Dateframe` | 307 | 2 | одна дата | Служебный справочник дат и периода для осей. |
| `dim_features.parquet` | `DIM_Features` | 73 | 4 | один признак модели | Каталог 73 признаков: тип, исходное поле, группа. |
| `dim_models.parquet` | `DIM_Models` | 1 | 11 | одна модель | Паспорт модели курса. |
| `dim_model_metrics.parquet` | `DIM_ModelMetrics` | 1 | 44 | одна модель | Метрики val/test/productive при рабочем пороге. |
| `dim_samples.parquet` | `DIM_Samples` | 4 | 7 | один срез | Срезы practice/control/test/productive и их размеры. |
| `fact_decision_lag.parquet` | `FACT_DecisionLag` | 20 584 | 7 | карточка × модель | Время от карточки до рекомендации и вердикта. |
| `fact_importance.parquet` | `FACT_Importance` | 292 | 11 | модель × срез × признак | Важность признаков по срезам. |
| `fact_inference_log.parquet` | `FACT_InferenceLog` | 20 584 | 12 | карточка × модель | Стадии инференса и SLA. |
| `fact_recommendation.parquet` | `FACT_Recommendation` | 20 584 | 14 | карточка × модель | Рекомендация по карточке и топ-3 вклада. |
| `fact_score.parquet` | `FACT_Score` | 41 734 | 7 | карточка × модель | Вероятность, решение, база и шкала. |
| `fact_shap.parquet` | `FACT_Shap` | 1 763 461 | 9 | карточка × модель × признак | таблица-мост для ассоциации вкладов SHAP. |
| `fact_split.parquet` | `FACT_Split` | 41 734 | 4 | карточка × модель | Принадлежность карточки к сплиту. |
| `fact_threshold_sweep.parquet` | `FACT_ThresholdSweep` | 723 | 10 | модель × срез × порог | Кривая порога: TP/FP/FN/TN и метрики. |

## Ключи и связи

* `EntityId` / `entity_id` — строковый ключ карточки; связывает `dim_cards` и все `fact_*`.
* `source_column` — ключ к `dim_features`; один признак модели.
* `model` — имя модели; в данных одна модель.
* `sample` / `split` — срезы; в `fact_shap` поле `split` играет роль `ShapSample`.
* `team` — номер набора практики **1–40** (рабочие 1–20); `RankInTeam` в модели нет.
* `sample_set` — `practice` (320) / `control` (80) / `other`.
* `base` — базовая линия SHAP, `score` — вероятность; проверка `σ(base + Σφ) = score` ≤ 5e-7.

## Имена в Qlik

| Parquet | Qlik | Комментарий |
|---|---|---|
| `entity_id` | `EntityId` | во всех `fact_*`; в `dim_cards` уже `EntityId` |
| `team` | `Team` | номер набора 1–40 |
| `sample_set` | `SampleSet` | practice / control / other |
| `rank` (`fact_shap`) | `ShapRank` | место вклада внутри карточки |
| `split` (`fact_shap`) | `ShapSample` | practice_320 / control_80 / test_3173 / productive_20584 |
| `score`, `threshold` (`fact_recommendation`) | `recommendation_score`, `recommendation_tau` | скор и порог на момент рекомендации |
| `split`, `threshold`, `tp`, `fp`, `fn`, `tn`, `precision`, `recall`, `f2` (`fact_threshold_sweep`) | `SweepSplit`, `Threshold`, `SweepTP`, `SweepFP`, `SweepFN`, `SweepTN`, `SweepPrecision`, `SweepRecall`, `SweepF2` | кривая порога |

## Таблицы и поля

### 1. `dim_calendar.parquet` → `DIM_Calendar`

**Строк:** 588 · **Полей:** 18 · **Грануляция:** одна дата

Календарь для осей и окон 7/30/90/180 дней.

| Поле parquet | Тип | Поле Qlik | Описание |
|---|---|---|---|
| `Дата` | date | `Дата` | Дата календаря; ключ к карточкам |
| `Номер недели` | int64 | `Номер недели` | Номер недели в году |
| `Год` | int64 | `Год` | Год даты |
| `Месяц` | int64 | `Месяц` | Номер месяца |
| `МесяцГод` | date | `МесяцГод` | Первое число месяца для оси `YYYY-MM` |
| `День` | int64 | `День` | День месяца |
| `ДеньМесяц` | date | `ДеньМесяц` | Дата без года для сезонных разрезов |
| `ДеньМесяц_Недели` | date | `ДеньМесяц_Недели` | День-месяц в пределах недели |
| `Дата_ДеньНедели` | date | `Дата_ДеньНедели` | Дата с днем недели |
| `Квартал` | int64 | `Квартал` | Номер квартала |
| `НеделяГод` | date | `НеделяГод` | Начало недели |
| `Неделя Год` | date | `Неделя Год` | Подпись недели в формате год-неделя |
| `День недели` | int64 | `День недели` | Номер дня недели |
| `_180 дней` | int64 | `_180 дней` | Окно 180 дней |
| `_90 дней` | int64 | `_90 дней` | Окно 90 дней |
| `_30 дней` | int64 | `_30 дней` | Окно 30 дней |
| `_7 дней` | int64 | `_7 дней` | Окно 7 дней |
| `Тип дня` | int64 | `Тип дня` | 1 будни, 2 предвыходной, 3 праздничные будни, 4 выходные/праздники |

### 2. `dim_cards.parquet` → `DIM_Cards`

**Строк:** 259 218 · **Полей:** 20 · **Грануляция:** одна карточка SOC

Карточки, метки, вердикты, наборы команд и длины полей.

| Поле parquet | Тип | Поле Qlik | Описание |
|---|---|---|---|
| `EntityId` | string | `EntityId` | ID карточки SOC, строковый ключ |
| `rule` | string | `Rule` | Правило корреляции SIEM |
| `host_target` | string | `HostTarget` | Хост цели |
| `host_attacker` | string | `HostAttacker` | Хост атакующего |
| `criticality` | string | `Criticality` | Критичность инцидента |
| `created` | timestamp UTC | `Created` | Дата-время создания карточки (UTC) |
| `card_date` | timestamp | `CalDate` | Дата карточки для связи с календарем |
| `month` | string | `month` | Месяц создания в формате `YYYY-MM` |
| `verdict` | string | `Verdict` | Вердикт аналитика SOAR |
| `y` | double | `y` | Истинная метка: 1 — инцидент, 0 — легитимно, NULL — без метки |
| `is_labelled` | int8 | `is_labelled` | 1 — метка известна; фильтр мер качества |
| `label_known_at` | timestamp UTC | `label_known_at` | Когда появился вердикт |
| `len_cmdline` | int32 | `len_cmdline` | Длина CMDLINE в символах |
| `len_commands` | int32 | `len_commands` | Длина JSON-поля «Команда» |
| `len_playbook` | int32 | `len_playbook` | Длина «Рекомендации по плейбуку» |
| `len_description` | int32 | `len_description` | Длина «Описание инцидента» |
| `len_comment` | int32 | `len_comment` | Длина «Комментарий» |
| `len_object_links` | int32 | `len_object_links` | Длина JSON-поля objectLinks |
| `team` | int64 | `Team` | Номер набора практики 1–40; NULL для остальных карточек |
| `sample_set` | string | `SampleSet` | `practice` / `control` / `other` |

### 3. `dim_dateframe.parquet` → `DIM_Dateframe`

**Строк:** 307 · **Полей:** 2 · **Грануляция:** одна дата

Служебный справочник дат и периода для осей.

| Поле parquet | Тип | Поле Qlik | Описание |
|---|---|---|---|
| `Дата` | date | `Дата` | Дата календаря; ключ к карточкам |
| `Период` | int64 | `Период` | Номер периода для осей и фильтров |

### 4. `dim_features.parquet` → `DIM_Features`

**Строк:** 73 · **Полей:** 4 · **Грануляция:** один признак модели

Каталог 73 признаков: тип, исходное поле, группа.

| Поле parquet | Тип | Поле Qlik | Описание |
|---|---|---|---|
| `source_column` | string | `source_column` | Признак модели; связь с `dim_features.source_column` |
| `kind` | string | `kind` | `card` — поле карточки; `engineered` — сконструированный признак |
| `card_field` | string | `card_field` | Исходное поле карточки; пусто у engineered |
| `group` | string | `FeatureGroup` | Группа признака: derived / text / numeric_len / categorical / ip / numeric_base |

### 5. `dim_models.parquet` → `DIM_Models`

**Строк:** 1 · **Полей:** 11 · **Грануляция:** одна модель

Паспорт модели курса.

| Поле parquet | Тип | Поле Qlik | Описание |
|---|---|---|---|
| `model` | string | `model` | Имя модели: `lgbm_gate1__v001` |
| `version` | int64 | `version` | Версия модели |
| `run_id` | string | `run_id` | Идентификатор прогона обучения |
| `dataset_id` | string | `dataset_id` | Датасет прогона |
| `features_id` | string | `features_id` | Вектор признаков |
| `tau` | double | `tau` | Рабочий порог модели |
| `split_scheme` | string | `split_scheme` | Схема разбиения: `stratified` / `time` |
| `seed` | int64 | `seed` | Seed разбиения |
| `boundary_entity_id` | int64 | `boundary_entity_id` | Граница productive: максимальный EntityId теста |
| `boundary_date` | timestamp UTC | `boundary_date` | Дата границы productive |
| `trained_at` | string | `trained_at` | Дата-время обучения |

### 6. `dim_model_metrics.parquet` → `DIM_ModelMetrics`

**Строк:** 1 · **Полей:** 44 · **Грануляция:** одна модель

Метрики val/test/productive при рабочем пороге.

| Поле parquet | Тип | Поле Qlik | Описание |
|---|---|---|---|
| `model` | string | `model` | Имя модели: `lgbm_gate1__v001` |
| `tau` | double | `tau` | Рабочий порог модели |
| `val_rows` | int64 | `val_rows` | Валидация: строк |
| `val_positives` | int64 | `val_positives` | Валидация: положительных карточек |
| `val_tp` | int64 | `val_tp` | Валидация: TP |
| `val_fp` | int64 | `val_fp` | Валидация: FP |
| `val_fn` | int64 | `val_fn` | Валидация: FN |
| `val_tn` | int64 | `val_tn` | Валидация: TN |
| `val_precision` | double | `val_precision` | Валидация: Precision |
| `val_recall` | double | `val_recall` | Валидация: Recall |
| `val_f1` | double | `val_f1` | Валидация: F1 |
| `val_f2` | double | `val_f2` | Валидация: F2 |
| `val_roc_auc` | double | `val_roc_auc` | Валидация: ROC-AUC |
| `val_pr_auc` | double | `val_pr_auc` | Валидация: PR-AUC |
| `val_brier` | double | `val_brier` | Валидация: Brier |
| `val_ece` | double | `val_ece` | Валидация: ECE |
| `test_rows` | int64 | `test_rows` | Тест: строк |
| `test_positives` | int64 | `test_positives` | Тест: положительных карточек |
| `test_tp` | int64 | `test_tp` | Тест: TP |
| `test_fp` | int64 | `test_fp` | Тест: FP |
| `test_fn` | int64 | `test_fn` | Тест: FN |
| `test_tn` | int64 | `test_tn` | Тест: TN |
| `test_precision` | double | `test_precision` | Тест: Precision |
| `test_recall` | double | `test_recall` | Тест: Recall |
| `test_f1` | double | `test_f1` | Тест: F1 |
| `test_f2` | double | `test_f2` | Тест: F2 |
| `test_roc_auc` | double | `test_roc_auc` | Тест: ROC-AUC |
| `test_pr_auc` | double | `test_pr_auc` | Тест: PR-AUC |
| `test_brier` | double | `test_brier` | Тест: Brier |
| `test_ece` | double | `test_ece` | Тест: ECE |
| `productive_rows` | int64 | `productive_rows` | Продуктив: строк |
| `productive_positives` | int64 | `productive_positives` | Продуктив: положительных карточек |
| `productive_tp` | int64 | `productive_tp` | Продуктив: TP |
| `productive_fp` | int64 | `productive_fp` | Продуктив: FP |
| `productive_fn` | int64 | `productive_fn` | Продуктив: FN |
| `productive_tn` | int64 | `productive_tn` | Продуктив: TN |
| `productive_precision` | double | `productive_precision` | Продуктив: Precision |
| `productive_recall` | double | `productive_recall` | Продуктив: Recall |
| `productive_f1` | double | `productive_f1` | Продуктив: F1 |
| `productive_f2` | double | `productive_f2` | Продуктив: F2 |
| `productive_roc_auc` | double | `productive_roc_auc` | Продуктив: ROC-AUC |
| `productive_pr_auc` | double | `productive_pr_auc` | Продуктив: PR-AUC |
| `productive_brier` | double | `productive_brier` | Продуктив: Brier |
| `productive_ece` | double | `productive_ece` | Продуктив: ECE |

### 7. `dim_samples.parquet` → `DIM_Samples`

**Строк:** 4 · **Полей:** 7 · **Грануляция:** один срез

Срезы practice/control/test/productive и их размеры.

| Поле parquet | Тип | Поле Qlik | Описание |
|---|---|---|---|
| `sample` | string | `Sample` | Срез важности: `practice` / `control` / `test` / `productive` |
| `label` | string | `SampleLabel` | Подпись среза для интерфейса |
| `role` | string | `role` | Роль среза: `course` / `control` / `eval` / `prod` |
| `cards_n` | int64 | `SampleCards` | Карточек в срезе |
| `labelled_n` | int64 | `labelled_n` | Размеченных карточек в срезе |
| `has_recommendations` | int64 | `has_recommendations` | 1 — для среза есть рекомендации |
| `sort_order` | int64 | `sort_order` | Порядок среза на оси |

### 8. `fact_decision_lag.parquet` → `FACT_DecisionLag`

**Строк:** 20 584 · **Полей:** 7 · **Грануляция:** карточка × модель

Время от карточки до рекомендации и вердикта.

| Поле parquet | Тип | Поле Qlik | Описание |
|---|---|---|---|
| `entity_id` | string | `entity_id` | ID карточки SOC, строковый ключ |
| `model` | string | `model` | Имя модели: `lgbm_gate1__v001` |
| `card_created_at` | timestamp UTC | `card_created_at` | Когда создана карточка |
| `recommendation_available_at` | timestamp UTC | `recommendation_available_at` | Когда рекомендация стала доступна |
| `label_known_at` | timestamp UTC | `label_known_at` | Когда появился вердикт |
| `decision_delay_s` | double | `decision_delay_s` | Создание карточки → рекомендация, с |
| `lead_s` | double | `lead_s` | Рекомендация → вердикт, с (может быть < 0) |

### 9. `fact_importance.parquet` → `FACT_Importance`

**Строк:** 292 · **Полей:** 11 · **Грануляция:** модель × срез × признак

Важность признаков по срезам.

| Поле parquet | Тип | Поле Qlik | Описание |
|---|---|---|---|
| `model` | string | `model` | Имя модели: `lgbm_gate1__v001` |
| `sample` | string | `sample` | Срез важности: `practice` / `control` / `test` / `productive` |
| `rank` | int64 | `rank` | Место признака по важности внутри среза |
| `source_column` | string | `source_column` | Признак модели; связь с `dim_features.source_column` |
| `mean_abs_shap` | float | `mean_abs_shap` | Средний |SHAP| признака в срезе |
| `std_shap` | float | `std_shap` | Стандартное отклонение SHAP в срезе |
| `mean_shap` | float | `mean_shap` | Средний SHAP признака в срезе |
| `mean_pos_shap` | double | `mean_pos_shap` | Средний положительный вклад |
| `mean_neg_shap` | double | `mean_neg_shap` | Средний отрицательный вклад |
| `share_pos` | double | `share_pos` | Доля положительных вкладов |
| `share` | float | `share` | Доля важности признака в срезе |

### 10. `fact_inference_log.parquet` → `FACT_InferenceLog`

**Строк:** 20 584 · **Полей:** 12 · **Грануляция:** карточка × модель

Стадии инференса и SLA.

| Поле parquet | Тип | Поле Qlik | Описание |
|---|---|---|---|
| `entity_id` | string | `entity_id` | ID карточки SOC, строковый ключ |
| `model` | string | `model` | Имя модели: `lgbm_gate1__v001` |
| `measure_mode` | string | `measure_mode` | Режим замера: `single` / `batch_throughput` |
| `construction_s` | double | `construction_s` | Сборка признаков, с |
| `transformation_s` | double | `transformation_s` | Преобразование, с |
| `inference_s` | double | `inference_s` | Скоринг модели, с |
| `explain_s` | double | `explain_s` | Расчет SHAP, с |
| `latency_s` | double | `latency_s` | Полная задержка на карточку, с |
| `sla_s` | double | `sla_s` | Целевой SLA, с |
| `is_within_sla` | int64 | `is_within_sla` | 1 — уложились в SLA |
| `score_origin` | string | `score_origin` | Источник скора: `model` / `cache` |
| `recommendation_available_at` | timestamp UTC | `recommendation_available_at` | Когда рекомендация стала доступна |

### 11. `fact_recommendation.parquet` → `FACT_Recommendation`

**Строк:** 20 584 · **Полей:** 14 · **Грануляция:** карточка × модель

Рекомендация по карточке и топ-3 вклада.

| Поле parquet | Тип | Поле Qlik | Описание |
|---|---|---|---|
| `entity_id` | string | `EntityId` | ID карточки SOC, строковый ключ |
| `model` | string | `model` | Имя модели: `lgbm_gate1__v001` |
| `decision` | string | `decision` | Решение модели: `Инцидент` / `Легитимно (False Positive)` |
| `score` | double | `recommendation_score` | Скор на момент рекомендации |
| `threshold` | double | `recommendation_tau` | Порог на момент рекомендации |
| `top1_field` | string | `top1_field` | Признак №1 по |SHAP| |
| `top1_value` | double | `top1_value` | Вклад признака №1 |
| `top2_field` | string | `top2_field` | Признак №2 по |SHAP| |
| `top2_value` | double | `top2_value` | Вклад признака №2 |
| `top3_field` | string | `top3_field` | Признак №3 по |SHAP| |
| `top3_value` | double | `top3_value` | Вклад признака №3 |
| `recommendation_text` | string | `recommendation_text` | Текст рекомендации аналитику |
| `model_version` | string | `model_version` | Версия модели в рекомендации |
| `recommendation_available_at` | timestamp UTC | `recommendation_available_at` | Когда рекомендация стала доступна |

### 12. `fact_score.parquet` → `FACT_Score`

**Строк:** 41 734 · **Полей:** 7 · **Грануляция:** карточка × модель

Вероятность, решение, база и шкала.

| Поле parquet | Тип | Поле Qlik | Описание |
|---|---|---|---|
| `entity_id` | string | `EntityId` | ID карточки SOC, строковый ключ |
| `model` | string | `model` | Имя модели: `lgbm_gate1__v001` |
| `split` | string | `split` | Срез данных: `train` / `valid` / `test` / `productive` |
| `score` | double | `score` | Вероятность инцидента по модели |
| `y_pred` | int8 | `y_pred` | Решение при пороге: 1 — инцидент, 0 — легитимно |
| `base` | double | `base` | Базовая линия SHAP в логарифме шансов |
| `scale` | string | `scale` | Шкала вкладов: `log_odds` |

### 13. `fact_shap.parquet` → `FACT_Shap`

**Строк:** 1 763 461 · **Полей:** 9 · **Грануляция:** карточка × модель × признак

Длинная таблица вкладов SHAP.

| Поле parquet | Тип | Поле Qlik | Описание |
|---|---|---|---|
| `entity_id` | string | `EntityId` | ID карточки SOC, строковый ключ |
| `model` | string | `model` | Имя модели: `lgbm_gate1__v001` |
| `split` | string | `ShapSample` | Срез SHAP: `practice_320` / `control_80` / `test_3173` / `productive_20584`; в Qlik — `ShapSample` |
| `source_column` | string | `source_column` | Признак модели; связь с `dim_features.source_column` |
| `shap` | float | `shap` | Вклад признака в логарифме шансов |
| `rank` | int16 | `ShapRank` | Место вклада по модулю внутри карточки |
| `direction` | string | `direction` | Направление вклада: `up` / `down` |
| `base` | double | `base` | Базовая линия SHAP в логарифме шансов |
| `scale` | string | `scale` | Шкала вкладов: `log_odds` |

### 14. `fact_split.parquet` → `FACT_Split`

**Строк:** 41 734 · **Полей:** 4 · **Грануляция:** карточка × модель

Принадлежность карточки к сплиту.

| Поле parquet | Тип | Поле Qlik | Описание |
|---|---|---|---|
| `entity_id` | string | `EntityId` | ID карточки SOC, строковый ключ |
| `split` | string | `split` | Срез данных: `train` / `valid` / `test` / `productive` |
| `model` | string | `model` | Имя модели: `lgbm_gate1__v001` |
| `split_scheme` | string | `split_scheme` | Схема разбиения: `stratified` / `time` |

### 15. `fact_threshold_sweep.parquet` → `FACT_ThresholdSweep`

**Строк:** 723 · **Полей:** 10 · **Грануляция:** модель × срез × порог

Кривая порога: TP/FP/FN/TN и метрики.

| Поле parquet | Тип | Поле Qlik | Описание |
|---|---|---|---|
| `model` | string | `model` | Имя модели: `lgbm_gate1__v001` |
| `split` | string | `SweepSplit` | Срез кривой порога: `val` / `test` / `productive` |
| `threshold` | double | `Threshold` | Порог τ на оси кривой |
| `tp` | int64 | `SweepTP` | True Positive при пороге |
| `fp` | int64 | `SweepFP` | False Positive при пороге |
| `fn` | int64 | `SweepFN` | False Negative при пороге |
| `tn` | int64 | `SweepTN` | True Negative при пороге |
| `precision` | double | `SweepPrecision` | Precision при пороге |
| `recall` | double | `SweepRecall` | Recall при пороге |
| `f2` | double | `SweepF2` | F2 при пороге |


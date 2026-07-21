# Data generation for testing
- Generate positive data and negative data, using *_config.yaml file
- Created at: 2026-July-17


negative data:
common:
 - empty data: "", null, na, unicode, emoji, sql injection, XSS,..
 - unique: ...
 - invalid value: not in value list: [a, b, c,..]
 - data type: string, integer, float, date, datetime,...
 - out of range:
    - string length: 1-10,..
    - numeric: 0 - 10,
    - date time: 01/01-2000 - 31/12/2001,..
 - format:
    - string: ....
    - datetime: ...

bussiness logic:
logic: col A = A1 -> col B with value list: [B1, B2, B3] must be B1 -> data: col A = A1, col B = [B2, B3]


Data:
    - type:
    - required:
    - range
    - format:
    - value_list: 
    - unique:
    - refrered:


AI response:
https://claude.ai/chat/f2f0605a-c9a5-421b-b3d0-7a588d12e4db
https://www.kimi.com/chat/19f6f038-be02-8ff4-8000-098ad02fc12f?chat_enter_method=change_model 
https://chatgpt.com/c/6a59db3a-3674-83ec-9178-3da41cad67bc 
https://openrouter.ai/chat?room=orc-1784274429-TI3HtkNSXVuvjhHvwRhn 


Folder strucuture
```
gen_data_tool/
├── requirements.txt
├── README.md
├── .env
├── app.py                          # entrypoint — kept at repo root, matches existing convention

└── src/
    ├── configs/                    # data, not code
    │   ├── account.yaml
    │   └── user.yaml
    │
    ├── models/
    │   └── config_models.py        # Pydantic schema + semantic validation (owns "is this config valid")
    │
    ├── providers/                  # unchanged — already working
    │   ├── faker_provider.py
    │   ├── uuid_provider.py
    │   ├── datetime_provider.py
    │   ├── integer_provider.py
    │   └── string_provider.py
    │
    ├── generators/
    │   ├── positive_rules.py       # all positive strategies, one file until it earns a split
    │   └── negative_rules.py       # all negative strategies, one file until it earns a split
    │
    ├── cross_field/
    │   └── evaluator.py            # condition evaluator for business rules
    │
    ├── generation/
    │   ├── dataset_generator.py    # accepts GenerationPlan
    │   ├── row_generator.py        # assembles pos + neg rows
    │   ├── column_generator.py     # dispatches to pos/neg generators + provider (owns the string/uuid dispatch decision)
    │   └── planner.py              # replaces generation_mode.py — total_N → coverage plan
    │
    ├── exporters/                  # unchanged
    │   ├── parquet_exporter.py
    │   └── csv_exporter.py
    │
    ├── utils/
    │   ├── constants.py            # EMPTY_LIST, INVALID_FORMATS, etc.
    │   └── resolver.py             # NEW — resolves ${EMPTY_LIST}/${NOW}/${INVALID_DATETIME_FORMAT} against constants
    │
    └── tests/
        ├── unit/
        └── integration/
```

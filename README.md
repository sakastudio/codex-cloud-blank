# codex-cloud-blank

Codex Cloud で、基本指示の置き換えと同梱 skill の無効化が効くかを確かめるための空の repo。

- `.codex/config.toml`: `model_instructions_file`・`skills.include_instructions = false`・`skills.bundled.enabled = false`
- `.codex/system.md`: 置き換え後の基本指示。効いていれば返答の先頭に `[BLANK-SYS-4821]` が出る

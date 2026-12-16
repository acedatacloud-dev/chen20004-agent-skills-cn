# Contributing

欢迎提交新技能、修正工作流或补充检查清单。

## 新增技能

1. 在 `skills/` 下新建目录，目录名用小写下划线命名。
2. 放入 `SKILL.md`（触发场景、输入、工作流、检查清单、交付标准）和 `skill.yaml`（`name`、`title`、`description`、`category`，其中 `name` 必须与目录名一致）。
3. 在 README 的技能目录表中登记一行。
4. 方法参考自公开项目时，在 `SKILL.md` 中保留来源链接，并同步更新 `ATTRIBUTION.md`。
5. 提交前运行校验：

```bash
python3 tools/validate_skills.py
python3 -m unittest discover -s tests
```

不要提交密钥、个人数据或未获许可的第三方素材。

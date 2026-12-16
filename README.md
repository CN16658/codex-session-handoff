# codex-session-handoff

为 Codex 的跨会话工作保存一份交接文档，让接手会话先读清楚项目路线、当前进度和验证结果，再从明确的下一步继续。

## 安装

```sh
npx skills add CN16658/codex-session-handoff --skill codex-session-handoff
```

也可以把包含 `SKILL.md` 的 `codex-session-handoff` 目录放入 Codex 的用户级 Skill 目录，再用 `$codex-session-handoff` 调用。

## 使用

- 在源会话说「`$codex-session-handoff` 整理本次交接」。文档保存在项目根目录的 `.codex/handoffs/`，文件名包含源会话标题、时间戳和完整 ID。
- 让 Codex 新建会话时，在请求中写明具体模型和思考强度。新会话会收到交接文件的路径，并先读完文档再接手。
- 手动接手时，可以提供文档路径，也可以 `@` 旧会话或贴会话链接，由接手会话定位对应文档。

自动创建会话和回查旧会话依赖当前 Codex 环境提供相应能力。也可以在新会话里直接提供已保存的交接文档。

## 许可

[MIT](LICENSE)

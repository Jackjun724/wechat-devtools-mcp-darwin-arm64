# wechat-devtools-mcp-darwin-arm64

A fork of [WaterTian/wechat-devtools-mcp](https://github.com/WaterTian/wechat-devtools-mcp) (v0.9.6)
that fixes the macOS `wechat_ide(action="open", cdp_enabled=True)` bug where the IDE starts but
the project is never loaded.

## Why this fork

Upstream's GitHub repository ships **docs and the skill only** — the Python source lives entirely
in the published PyPI wheel. To distribute a fix for the bug below, the full Python source needed
to be re-published as a separate package; this repository is that distribution.

## The bug

On macOS, `wechat_ide(action="open", cdp_enabled=True, project_path=<path>)` runs the underlying
WeChat DevTools NW.js binary with `--remote-debugging-port=9222 --project=<path>`. The NW.js
binary does not recognise `--project`, so the IDE comes up empty even though CDP is wired up.

Symptom:

```
wechat_ide(action="open", project_path="…/dist", cdp_enabled=True)
→ IDE window opens, but "no project loaded" — `curl :9222/json` shows only the entrance page
```

## The fix

The CDP launch path now mirrors what the regular CLI launch already does correctly: start the
IDE binary with `--remote-debugging-port=9222` only, then load the project via the CLI
(`cli open --project <path>`) once the IDE's service port comes up.

Source diff against `wechat_devtools_mcp/tools/ide.py` in upstream 0.9.6:

```diff
@@ -123,12 +123,8 @@
         except (FileNotFoundError, NotImplementedError) as e:
             return _fail(ErrorCode.CLI_NOT_FOUND, str(e))

+        # NW.js binary does not parse --project; load the project via CLI below.
         cmd_args = list(cmd_prefix) + ["--remote-debugging-port=9222"]
-        if params.project_path:
-            if sys.platform == "darwin":
-                cmd_args.append(f"--project={params.project_path}")
-            else:
-                cmd_args.extend(["--project", params.project_path])

         await _kill_existing_ide(kill_pattern)
     else:
@@ -162,6 +158,29 @@

         cdp_note = "CDP 调试端口已开启（9222）" if params.cdp_enabled else ""

+        # CDP 路径下 NW.js 二进制无法加载项目，需通过 CLI 二次调用
+        if params.cdp_enabled and params.project_path:
+            cli_open_args = ["open"]
+            cli_open_args.extend(_build_global_args(
+                project_path=params.project_path,
+                appid=params.appid,
+                port=params.port,
+                lang=params.lang,
+            ))
+            last_err = ""
+            for attempt in range(6):
+                await asyncio.sleep(3)  # 等 IDE 的 CLI 服务端口起来
+                cli_res = await _run_cli(*cli_open_args, timeout=60)
+                if cli_res["success"]:
+                    break
+                last_err = cli_res.get("stderr") or cli_res.get("stdout") or ""
+            else:
+                return _fail(
+                    ErrorCode.UNKNOWN_ERROR,
+                    f"IDE 已启动但项目加载失败：{last_err}",
+                    hint="确认微信开发者工具 设置 → 安全 → 服务端口 已开启。",
+                )
+
         # CDP 启动健康检查：采集 5 秒日志，检测启动阶段致命错误
         if params.cdp_enabled:
             await asyncio.sleep(5)  # 等待小程序页面加载
```

## Install (from source)

```bash
uv tool install --from git+https://github.com/Jackjun724/wechat-devtools-mcp-darwin-arm64 \
  wechat-devtools-mcp-darwin-arm64 --force
```

This installs the same `wechat-devtools-mcp` console script as upstream, so the existing MCP
client configuration keeps working:

```json
{
  "mcpServers": {
    "wechat-devtools": {
      "command": "wechat-devtools-mcp",
      "env": {
        "WECHAT_DEVTOOLS_CLI": "/Applications/wechatwebdevtools.app/Contents/MacOS/cli",
        "WECHAT_PROJECT_PATH": "/absolute/path/to/your/miniprogram"
      }
    }
  }
}
```

## Prerequisites (unchanged from upstream)

1. **微信开发者工具 → Settings → Security → Service Port** must be enabled — the fix depends on
   the CLI being able to talk to the running IDE.
2. macOS WeChat DevTools installed at `/Applications/wechatwebdevtools.app`.

## Relationship to upstream

- License: MIT (preserved, see [LICENSE](./LICENSE))
- Upstream author: [@WaterTian](https://github.com/WaterTian)
- Tooling docs (`MCP_DOC.md`, the wechat-devtools Skill) — refer to upstream:
  <https://github.com/WaterTian/wechat-devtools-mcp>

If upstream merges an equivalent fix, this fork will be deprecated.

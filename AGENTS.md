# AGENTS.md

<!-- BEGIN MANAGED WORKSPACE BLOCK v1 -->

## Unified workspace control plane

This repository is part of the `E:\Developer` unified agentic workspace. The root control plane lives in `E:\Developer\.devin`; this block and the portable `.devin/hooks/pre_tool_guard.py` copy are generated artifacts. Update the root canon and regenerate instead of hand-editing this managed block.

Precedence: this repository's `AGENTS.md` and project-specific `.devin` configuration own project architecture and workflow. The workspace layer contributes universal safety rules and routing context; it does not replace product, Unity, or upstream project instructions.

Universal safety rules:

- Never commit, print, expose, copy, or casually read real secrets, dotenv files, private keys, certificates, credential stores, machine-local MCP files, or token-bearing KitWright URLs.
- Do not perform destructive filesystem operations, git-history rewriting or force pushes, cloud/email/DNS mutations, domain purchases, real email sends, or repository publishing without explicit user approval for that action.
- Treat hooks and permission rules as guardrails, not proof of security. Use least-privilege credentials and prefer OAuth or project-scoped configuration over static broadly-scoped tokens.
- Do not claim verification that was not performed. If Unity, Blender, MCP services, tests, or external systems are unavailable, report that directly.
- Keep generated or managed files synchronized through `E:\Developer\.devin\scripts\generate_workspace_shims.py` and validate drift with `E:\Developer\.devin\scripts\validate_workspace.py`.
- External-service integrations are project opt-in and registry-driven. The authoritative catalog is `E:\Developer\.devin\workspace\integrations.json`; generated `.devin/mcp_config.json`, exact MCP permissions, `disabledTools`, and `.devin/guard-policy.json` must not be hand-edited.
- `.devin/mcp_config.json` is committable only because it must remain free of secrets and machine-local paths. `.devin/mcp_config.local.json` is ignored and may contain machine-local launch paths or credentials; never print or commit it.

External repositories under `Git Repositories/external/` are upstream-owned. Their instructions apply only inside those repositories and must not be generalized into owned projects.

<!-- END MANAGED WORKSPACE BLOCK -->

Guidance for AI agents and contributors working on this repository.

## Project Status

This is a modernized Blender 5.2 extension (v1.0.0) derived from the
original Cats Blender Plugin. The codebase has been stripped of legacy
features and rebuilt around a smaller, maintainable core.

## Key Constraints

- **Blender 5.2 LTS only.** Do not add version branches for older Blender.
- **No network access.** All features must work offline. Do not add
  `requests`, `urllib`, `webbrowser`, or any network-dependent code.
- **No MMD tools.** Do not reintroduce `mmd_tools_local` or any MMD-
  specific functionality.
- **No `bl_info`.** Use `blender_manifest.toml` for metadata.
- **Relative imports.** Use `from . import` and `from .. import` style.
  Do not manipulate `sys.path`.
- **Extension packaging.** The package must validate and build with
  Blender's `extension validate` and `extension build` commands.

## Build & Test Commands

```bash
# Compile check
python -m compileall -q .

# Validate manifest
blender --background --factory-startup --command extension validate .

# Rebuild extension zip (validate + build, writes build/*.zip)
python scripts/build.py

# Build extension package directly
blender --background --factory-startup --command extension build --source-dir . --output-dir build/

# Run all tests
python tests/run.py -b blender -t "*" -c true -v true

# Run specific test
python tests/run.py -b blender -t "registration" -c true -v true
```

## Test Conventions

- Tests are in `tests/*.test.py`.
- Tests use **programmatically generated fixtures** (created in-script
  via `bpy.ops`). No external `.blend` files or downloads.
- Tests must have **explicit assertions** and must not report false
  success.
- The test runner loads the addon via `importlib.util.spec_from_file_location`
  as module `cats`.

## Removed Modules (Do Not Reintroduce)

- `extern_tools/mmd_tools_local`
- `extern_tools/google_trans_new`
- `tools/supporter.py`
- `tools/copy_protection.py`
- `tools/eyetracking.py`
- `tools/credits.py`
- `tools/atlas.py`
- `tools/importer.py`
- `tools/fbx_patch.py`
- `tools/armature.py` (Fix Model)
- `ui/supporter.py`, `ui/copy_protection.py`, `ui/eye_tracking.py`,
  `ui/credits.py`, `ui/bone_root.py`, `ui/settings_updates.py`

## Architecture Notes

- `__init__.py`: Entry point. Registers/unregisters all classes.
- `extensions.py`: Scene property definitions (was `extentions.py`).
- `tools/register.py`: `@register_wrap` decorator and class ordering.
- `tools/translations.py`: UI translation system (CSV-based, offline).
- `tools/translate.py`: Bone/shapekey name translation (dictionary-based,
  offline).
- `tools/export.py`: Native FBX export (extracted from former importer).
- `tools/settings.py`: Settings persistence via
  `bpy.utils.extension_path_user()`.

## Common Pitfalls

- **Circular imports**: `tools/translations.py` must not import
  `tools/settings.py` at module level (causes circular import via
  `translate.py`). Use lazy imports inside functions instead.
- **Operator type names**: Blender registers operators as
  `CATEGORY_OT_name` (category uppercased, name as-is). E.g.
  `cats_manual.start_pose_mode` -> `CATS_MANUAL_OT_start_pose_mode`.
- **Extension writable path**: Do not write to the extension install
  directory. Use `bpy.utils.extension_path_user(__package__, ...)`.

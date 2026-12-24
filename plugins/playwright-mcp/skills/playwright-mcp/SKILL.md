---
name: playwright-mcp
description: Use when the user requests website navigation, browser inspection, screenshots, PDF export, form interaction, or web UI testing through the Playwright MCP server bundled with this plugin.
---

# Playwright MCP

Use the Playwright MCP server provided by this plugin for browser automation tasks in ZCode.

## Operating rules

- Use the tools exposed by this plugin's Playwright MCP server.
- Do not silently switch to a CLI, shell command, Selenium, or another browser tool when an MCP call fails. Report the failure and ask before using an alternative.
- Inspect the page with `browser_snapshot` before choosing element references.
- Prefer accessible roles, labels, and visible text when locating elements.
- Verify important actions by checking the resulting page state, not merely by assuming a click succeeded.
- Do not submit forms that create purchases, payments, account changes, messages, or other consequential actions without the user's explicit approval.
- Avoid entering real passwords, API keys, or other secrets into websites unless the user explicitly directs a secure, necessary workflow.

## Common tools

### Navigation and inspection

- `browser_navigate` — open a URL.
- `browser_snapshot` — capture the current accessibility snapshot.
- `browser_tabs` — inspect or manage browser tabs.
- `browser_evaluate` — evaluate a read-only page expression when appropriate.

### Capture

- `browser_take_screenshot` — capture a page screenshot.
- `browser_pdf_save` — export the current page to PDF; requires the plugin's PDF capability.

### Interaction

- `browser_click` — click a page element.
- `browser_type` — type into an editable element.
- `browser_fill_form` — fill supported form fields.
- `browser_select_option` — select a dropdown option.
- `browser_press_key` — send a keyboard key.
- `browser_wait_for` — wait for expected text or a page condition.
- `browser_find` — search for page content or elements.

## Recommended workflow

1. Navigate to the requested URL.
2. Capture a snapshot and inspect the page structure.
3. Identify the target using accessible information.
4. Perform only the requested interaction.
5. Verify the visible result with a fresh snapshot or a specific check.
6. Return the exact outcome and any relevant screenshot or PDF artifact.

name: Playwright MCP
description: Playwright automation for web testing, screenshots, PDFs, and browser control via MCP

---

# Playwright MCP Plugin

This plugin provides Microsoft Playwright's web automation capabilities through MCP (Model Context Protocol), enabling you to:

- Take screenshots of web pages
- Generate PDFs from web content
- Capture accessibility snapshots
- Navigate to websites
- Control browser tabs and windows
- Automate form interactions
- Extract page content

## Available Tools

### Core Browser Operations
- `browser_navigate` - Navigate to a URL
- `browser_close` - Close the browser and all tabs
- `browser_tabs` - List, create, close, or select browser tabs
- `browser_resize` - Resize the browser window

### Content Capture
- `browser_take_screenshot` - Take screenshots of web pages
- `browser_snapshot` - Capture accessibility snapshots (better than screenshots)
- `browser_pdf_save` - Generate PDF files from web content

### Interaction
- `browser_click` - Click on page elements
- `browser_type` - Type text into editable elements
- `browser_fill_form` - Fill multiple form fields
- `browser_select_option` - Select dropdown options
- `browser_hover` - Hover over elements
- `browser_press_key` - Press keyboard keys

### Advanced Features
- `browser_evaluate` - Execute JavaScript expressions
- `browser_console_messages` - Get browser console messages
- `browser_find` - Search page content
- `browser_wait_for` - Wait for text or time delays

## Usage

After installation, use Playwright tools through your ZCode interface. Example tasks:

- "Take a screenshot of https://example.com"
- "Generate a PDF from https://news.ycombinator.com"
- "Capture an accessibility snapshot of the current page"
- "Navigate to https://example.com and check for 'Example Domain'"
- "Fill out the login form on https://login.example.com"

## Setup

The plugin uses Playwright MCP server (v0.0.87) for browser automation. The server will be automatically started when needed.

### Requirements
- Node.js runtime
- Playwright browser binaries (downloaded automatically on first use)

### Security Limitations
- Only supports http/https URLs
- Localhost and private network access may be restricted
- File operations are limited to the workspace directory

## Troubleshooting

### Common Issues
- **Browser not starting**: Ensure Node.js is installed and accessible
- **PDF generation fails**: Check file permissions and available disk space
- **Navigation timeouts**: Some websites may block automated access
- **Missing tools**: Verify the MCP server connection is established

### Getting Help
For detailed Playwright documentation, see: https://playwright.dev/
For MCP protocol information, see: https://modelcontextprotocol.io/
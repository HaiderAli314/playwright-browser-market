# Playwright MCP for ZCode

> Microsoft Playwright automation tools for web testing, screenshots, PDF generation, and browser control via Model Context Protocol (MCP)

## Overview

This repository provides a ZCode marketplace for the Playwright MCP plugin, enabling powerful web automation capabilities through Microsoft Playwright's browser automation tools integrated with ZCode's MCP architecture.

## Features

### Core Browser Operations
- **Navigation**: Navigate to websites and manage browser history
- **Browser Management**: Open, close, and manage browser tabs and windows
- **Window Control**: Resize and position browser windows

### Content Capture
- **Screenshots**: Capture high-quality screenshots of web pages
- **PDF Generation**: Generate PDF files from web content
- **Accessibility Snapshots**: Capture accessibility snapshots for testing

### Web Interaction
- **Element Interaction**: Click, hover, and interact with page elements
- **Form Handling**: Fill forms, select options, and submit data
- **Text Input**: Type text and simulate keyboard input
- **File Upload**: Upload files to web applications

### Advanced Features
- **JavaScript Execution**: Run custom JavaScript in browser context
- **Console Access**: Retrieve browser console messages
- **Network Monitoring**: Monitor and inspect network requests
- **Wait Conditions**: Wait for specific elements or conditions

## Prerequisites

- Node.js (v20 or higher)
- ZCode with MCP support
- npm (comes with Node.js)
- Internet connection for initial package download
- Playwright browser binaries (automatically downloaded on first use)

## Installation

### 1. Add Marketplace to ZCode

1. Open Plugin Marketplace
2. Select Add → Add plugin marketplace
3. Enter `HaiderAli314/playwright-browser-market`
4. Review and acknowledge the third-party marketplace security warning
5. Add the marketplace
6. Restart ZCode

### 2. Install Playwright MCP Plugin

1. Open ZCode marketplace interface
2. Navigate to the "playwright-browser-market"
3. Find and install the "Playwright MCP" plugin
4. Wait for dependencies to install automatically

### 3. Verify Installation

After installation, you can test the plugin functionality with a simple command:
```
Take a screenshot of https://example.com
```

**Note**: Tool discovery is immediate, but browser operations require internet connectivity and may be blocked by some websites.

## Usage Examples

### Basic Navigation
```
Navigate to https://example.com
```

### Screenshot Capture
```
Take a screenshot of https://github.com and save as github-screenshot.png
```

### PDF Generation
```
Generate a PDF from https://news.ycombinator.com and save as hacker-news.pdf
```

### Form Interaction
```
Navigate to https://example.com/login
Fill the username field with "testuser"
Fill the password field with "[your-password]"
Click the login button
```

### Browser Management
```
Create a new tab
Navigate to https://google.com in the new tab
List all open tabs
Close the current tab
```

## Available Tools

| Tool Category | Tools |
|---------------|-------|
| **Navigation** | `browser_navigate`, `browser_navigate_back`, `browser_tabs` |
| **Content Capture** | `browser_take_screenshot`, `browser_snapshot`, `browser_pdf_save` |
| **Interaction** | `browser_click`, `browser_type`, `browser_fill_form`, `browser_select_option`, `browser_hover`, `browser_press_key` |
| **Advanced** | `browser_evaluate`, `browser_console_messages`, `browser_network_requests`, `browser_wait_for` |

## Security Limitations

**Important Security Considerations**

The Playwright MCP plugin provides powerful browser automation capabilities, but it operates with the same security model as other ZCode third-party plugins. Users should be aware of the following:

- **External Process Execution**: The plugin launches an external MCP server process that runs in the background.
- **Local Execution Trust**: ZCode grants third-party plugins limited trust to execute code locally, similar to other marketplace plugins.
- **Environment Variables**: The plugin inherits the environment variables from the ZCode Agent session.
- **Browser Automation Risks**: Playwright provides full browser control, which can be used for potentially dangerous operations if misused.
- **File System Access**: File and network access limitations may apply depending on system configuration.
- **Network Access**: The plugin requires internet connectivity for initial browser binary downloads.

**Do not consider this plugin as a secure, sandboxed solution for untrusted web content.** The plugin provides powerful capabilities but should be used with appropriate caution and awareness of the risks associated with browser automation.

## Troubleshooting

### Common Issues

**Browser not starting**
- Ensure Node.js is installed and accessible
- Check Playwright browser binaries: `npx playwright install`

**PDF generation fails**
- Verify file permissions and available disk space
- Check that the target URL loads properly

**Navigation timeouts**
- Some websites may block automated access
- Try different URLs or check network connectivity

**Plugin not found**
- Verify marketplace path is correctly added to ZCode settings
- Check that the plugin is properly installed in the marketplace

### Getting Help

- **Playwright Documentation**: https://playwright.dev/
- **MCP Protocol Information**: https://modelcontextprotocol.io/
- **ZCode Marketplace Guide**: Refer to ZCode documentation

## Development

### Project Structure

```
playwright-browser-market/
├── README.md
├── .gitignore
├── marketplace.json
└── plugins/
    └── playwright-mcp/
        ├── .zcode-plugin/
        │   └── plugin.json
        └── SKILL.md
```

### Manual Testing

After installation, test the plugin functionality through ZCode interface:

1. **Tool Discovery**: Check that Playwright MCP tools appear in ZCode
2. **Browser Operations**: Try basic commands like taking screenshots
3. **PDF Generation**: Test PDF creation capabilities

**Note**: Some websites may block automated access. Test with multiple URLs if issues occur.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Test your changes
4. Submit a pull request

## License

This repository currently has no license. This is an independent ZCode marketplace integration that uses Microsoft's official `@playwright/mcp` package. Upstream package licensing is separate from this independent marketplace wrapper.

## Support

For issues and questions:
- Create an issue in this repository
- Check the troubleshooting section above
- Refer to the official Playwright documentation

--- 

**Note**: This marketplace is designed for ZCode with MCP support. Ensure your ZCode installation supports MCP protocol for full functionality.
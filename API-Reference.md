# API Reference: Snippets Chrome Extension

## Overview

This document provides comprehensive API reference for the Snippets Chrome Extension, including all public functions, data structures, message formats, and configuration options.

## Table of Contents

- [Global Functions](#global-functions)
- [Background Script API](#background-script-api)
- [Content Script API](#content-script-api)
- [Popup Interface API](#popup-interface-api)
- [Data Structures](#data-structures)
- [Message Formats](#message-formats)
- [Configuration](#configuration)
- [Storage Schema](#storage-schema)
- [Error Codes](#error-codes)

## Global Functions

### Clipboard Operations

#### `copySnippet(snippetId: string) → Promise<void>`

Copies a snippet's content to the system clipboard.

**Parameters:**
- `snippetId` (string): Unique identifier of the snippet to copy

**Example:**
```javascript
await copySnippet('snippet-123');
```

**Error Handling:**
- Throws error if snippet not found
- Falls back to `document.execCommand` if modern clipboard API unavailable

#### `deleteSnippet(snippetId: string) → Promise<void>`

Deletes a snippet after user confirmation.

**Parameters:**
- `snippetId` (string): Unique identifier of the snippet to delete

**Example:**
```javascript
await deleteSnippet('snippet-123');
```

**Behavior:**
- Shows confirmation dialog
- Reloads popup on successful deletion
- Shows error notification on failure

#### `editSnippet(snippetId: string) → void`

Placeholder function for snippet editing (future implementation).

**Parameters:**
- `snippetId` (string): Unique identifier of the snippet to edit

**Current Behavior:**
- Shows "Edit functionality coming soon!" notification

#### `openUrlInNewTab(url: string) → void`

Opens a URL in a new browser tab.

**Parameters:**
- `url` (string): The URL to open (will add http:// if protocol is missing)

**Behavior:**
- Opens URL in new background tab (not focused)
- Automatically adds http:// protocol if missing
- Logs the action to console for debugging

### Utility Functions

#### `escapeHtml(text: string) → string`

Escapes HTML characters to prevent XSS attacks.

**Parameters:**
- `text` (string): Text to escape

**Returns:** Escaped HTML string

**Example:**
```javascript
const safeHtml = escapeHtml('<script>alert("xss")</script>');
// Returns: &lt;script&gt;alert(&quot;xss&quot;)&lt;/script&gt;
```

#### `formatDate(dateString: string) → string`

Formats ISO date string to localized date format.

**Parameters:**
- `dateString` (string): ISO 8601 date string

**Returns:** Localized date string

**Example:**
```javascript
const formatted = formatDate('2025-01-01T10:00:00Z');
// Returns: "1/1/2025" (localized format)
```

#### `isValidUrl(string: string) → boolean`

Detects if a string contains a valid URL pattern.

**Parameters:**
- `string` (string): Text to test for URL pattern

**Returns:** true if the string contains a valid URL, false otherwise

**URL Detection Logic:**
1. Trim whitespace from input
2. Test against common URL regex pattern
3. Validate using URL constructor with protocol fallback
4. Return false for non-URL text

**Example:**
```javascript
isValidUrl('https://github.com/user/repo'); // Returns: true
isValidUrl('Visit google.com for search'); // Returns: false
isValidUrl('This is just text'); // Returns: false
```

## Background Script API

### Message Handlers

#### `handleSaveSnippet(snippetData: Object, callback: Function) → void`

Processes snippet creation requests.

**Parameters:**
- `snippetData` (Object): Snippet data to save
- `callback` (Function): Response callback function

**Snippet Data Structure:**
```javascript
{
  title: string,      // Required: Snippet title
  content: string,    // Required: Snippet content
  category?: string,  // Optional: Category name
  tags?: string[],    // Optional: Array of tags
  url?: string,       // Optional: Source URL
  pageTitle?: string  // Optional: Source page title
}
```

**Response:**
```javascript
{
  success: boolean,
  snippet?: Object,   // Created snippet (on success)
  error?: string      // Error message (on failure)
}
```

#### `handleGetSnippets(filters: Object, callback: Function) → void`

Retrieves snippets with optional filtering.

**Parameters:**
- `filters` (Object): Optional filtering criteria
- `callback` (Function): Response callback function

**Filter Options:**
```javascript
{
  search?: string,    // Text to search in title/content/tags
  category?: string   // Filter by specific category
}
```

**Response:**
```javascript
{
  success: boolean,
  snippets: Object[], // Array of snippet objects
  error?: string      // Error message (on failure)
}
```

#### `handleDeleteSnippet(snippetId: string, callback: Function) → void`

Processes snippet deletion requests.

**Parameters:**
- `snippetId` (string): ID of snippet to delete
- `callback` (Function): Response callback function

**Response:**
```javascript
{
  success: boolean,
  error?: string  // Error message (on failure)
}
```

### Internal Functions

#### `validateSnippetData(snippetData: Object) → Object`

Validates snippet data before storage.

**Parameters:**
- `snippetData` (Object): Data to validate

**Returns:**
```javascript
{
  isValid: boolean,   // Whether validation passed
  errors: string[]    // Array of error messages
}
```

**Validation Rules:**
- `title` and `content` are required
- `title` max length: 200 characters
- `content` max length: 10,000 characters
- `tags` must be array if provided

#### `generateId() → string`

Generates unique identifier for snippets.

**Returns:** Unique string identifier

**Format:** `timestamp-randomPart` (e.g., `1640995200000-abc123`)

#### `initializeDefaultSettings() → void`

Creates default extension settings on first install.

**Creates:**
```javascript
{
  theme: 'light',
  maxSnippets: 1000,
  autoSave: true,
  keyboardShortcuts: {
    saveSnippet: 'Ctrl+Shift+S',
    showPopup: 'Ctrl+Shift+P'
  }
}
```

## Content Script API

### Event Handlers

#### `handleSaveSnippet() → Promise<void>`

Captures selected text and saves as snippet.

**Process:**
1. Gets selected text from page
2. Generates title from first line
3. Extracts page context (URL, title)
4. Sends message to background script
5. Shows user feedback

**Keyboard Shortcut:** `Ctrl+Shift+S`

#### `getSelectedText() → string`

Extracts currently selected text from webpage.

**Returns:** Selected text or empty string

#### `generateSnippetTitle(text: string) → string`

Creates snippet title from text content.

**Parameters:**
- `text` (string): Full text content

**Returns:** First line or truncated text (max 50 chars)

#### `getPageInfo() → Object`

Extracts current page information.

**Returns:**
```javascript
{
  url: string,        // Current page URL
  title: string,      // Page title
  domain: string      // Domain name
}
```

### Notification System

#### `showNotification(message: string, type: string) → void`

Displays user notification on webpage.

**Parameters:**
- `message` (string): Notification text
- `type` (string): Notification type ('success', 'error', 'warning', 'info')

**Example:**
```javascript
showNotification('Snippet saved successfully!', 'success');
```

#### `highlightSelection() → void`

Provides visual feedback for text selection.

**Behavior:**
- Temporarily highlights selected text
- Uses CSS animations for smooth feedback
- Automatically removes highlight after 1 second

## Popup Interface API

### UI Management

#### `initializePopup() → Promise<void>`

Initializes popup interface and loads data.

**Process:**
1. Loads snippets from storage
2. Loads user settings
3. Applies theme settings
4. Renders snippet list
5. Sets up event listeners

#### `loadSnippets() → Promise<void>`

Loads snippets from Chrome storage.

**Updates:** Global `snippets` and `filteredSnippets` arrays

#### `loadSettings() → Promise<void>`

Loads user settings from Chrome storage.

**Applies:** Theme settings to document body

#### `renderSnippets() → void`

Renders current snippet list in popup.

**Features:**
- Displays all filtered snippets
- Shows empty state if no snippets
- Creates interactive buttons for each snippet

#### `filterSnippets() → void`

Filters snippets based on current search term.

**Search Scope:** Title, content, and tags

#### `createSnippetElement(snippet: Object) → HTMLElement`

Creates DOM element for individual snippet.

**Parameters:**
- `snippet` (Object): Snippet data object

**Returns:** Configured DOM element with event listeners

### Event Handlers

#### `handleSearch(event: Event) → void`

Handles search input with debouncing.

**Debounce Delay:** 300ms

**Updates:** `currentFilter` and re-renders snippets

#### `handleKeydown(event: KeyboardEvent) → void`

Handles keyboard navigation in popup.

**Supported Shortcuts:**
- `Escape`: Clear search and focus
- `Ctrl+F` / `Cmd+F`: Focus search input

## Data Structures

### Snippet Object

```javascript
{
  id: string,              // Unique identifier
  title: string,           // Snippet title (required)
  content: string,         // Snippet content (required)
  category: string,        // Category name (default: 'general')
  tags: string[],          // Array of tags (default: [])
  url: string,             // Source URL (optional)
  pageTitle: string,       // Source page title (optional)
  createdAt: string,       // ISO 8601 creation timestamp
  updatedAt: string,       // ISO 8601 last update timestamp
  isUrl?: boolean          // Auto-detected: true if content is a valid URL
}
```

### URL Snippet Features

URL snippets receive special treatment in the UI:

**Visual Indicators:**
- Blue-colored content text
- Underlined text styling
- 🔗 URL type badge
- Dedicated URL button in actions

**Functionality:**
- URL button opens link in new background tab
- Copy button copies URL to clipboard
- Standard edit/delete operations available

### Settings Object

```javascript
{
  theme: string,           // 'light' | 'dark' | 'auto'
  maxSnippets: number,     // Maximum snippets to store
  autoSave: boolean,       // Auto-save clipboard content
  keyboardShortcuts: {
    saveSnippet: string,   // Save shortcut (e.g., 'Ctrl+Shift+S')
    showPopup: string      // Popup shortcut (e.g., 'Ctrl+Shift+P')
  }
}
```

### Message Format

```javascript
{
  action: string,          // Action type (required)
  data?: Object,           // Action data (optional)
  id?: string             // Snippet ID for delete operations
}
```

## Message Formats

### Save Snippet Message

**Request:**
```javascript
{
  action: 'SAVE_SNIPPET',
  data: {
    title: string,
    content: string,
    category?: string,
    tags?: string[],
    url?: string,
    pageTitle?: string
  }
}
```

**Response:**
```javascript
{
  success: boolean,
  snippet?: Object,    // Created snippet
  error?: string       // Error message
}
```

### Get Snippets Message

**Request:**
```javascript
{
  action: 'GET_SNIPPETS',
  filters?: {
    search?: string,
    category?: string
  }
}
```

**Response:**
```javascript
{
  success: boolean,
  snippets: Object[],  // Array of snippets
  error?: string       // Error message
}
```

### Delete Snippet Message

**Request:**
```javascript
{
  action: 'DELETE_SNIPPET',
  id: string
}
```

**Response:**
```javascript
{
  success: boolean,
  error?: string   // Error message
}
```

## Configuration

### Manifest Configuration

```json
{
  "manifest_version": 3,
  "name": "Snippets - Text Snippet Manager",
  "version": "1.0.0",
  "description": "A powerful Chrome extension for managing and organizing text snippets with clipboard integration",

  "permissions": [
    "storage",        // Chrome Storage API
    "clipboardRead",  // Read clipboard
    "clipboardWrite", // Write to clipboard
    "activeTab",      // Access current tab
    "contextMenus",   // Context menu integration
    "scripting"       // Execute scripts in tabs
  ],

  "host_permissions": [
    "https://*/*",
    "http://*/*"
  ],

  "background": {
    "service_worker": "background.js"
  },

  "action": {
    "default_popup": "popup.html",
    "default_title": "Snippets"
  },

  "options_page": "options.html",

  "content_scripts": [{
    "matches": ["<all_urls>"],
    "js": ["content.js"],
    "css": ["content.css"],
    "run_at": "document_end"
  }],

  "commands": {
    "save-snippet": {
      "suggested_key": {
        "default": "Ctrl+Shift+S",
        "mac": "Command+Shift+S"
      },
      "description": "Save selected text as snippet"
    },
    "show-popup": {
      "suggested_key": {
        "default": "Ctrl+Shift+P",
        "mac": "Command+Shift+P"
      },
      "description": "Show snippets popup"
    }
  }
}
```

### Webpack Configuration

```javascript
module.exports = {
  mode: 'production',
  entry: {
    background: './src/background/background.js',
    content: './src/content/content.js',
    popup: './src/popup/popup.js',
    options: './src/options/options.js'
  },
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].js'
  },
  plugins: [
    new CopyPlugin({
      patterns: [
        { from: 'manifest.json', to: 'manifest.json' },
        { from: 'src/content/content.css', to: 'content.css' }
      ]
    }),
    new HtmlWebpackPlugin({
      template: './src/popup/popup.html',
      filename: 'popup.html',
      chunks: ['popup']
    })
  ]
};
```

## Storage Schema

### Chrome Storage Structure

```javascript
// chrome.storage.local
{
  "snippets": [
    {
      "id": "1640995200000-abc123",
      "title": "JavaScript Function",
      "content": "function example() {\n  return 'Hello World';\n}",
      "category": "code",
      "tags": ["javascript", "function"],
      "url": "https://developer.mozilla.org",
      "pageTitle": "MDN Web Docs",
      "createdAt": "2025-01-01T10:00:00.000Z",
      "updatedAt": "2025-01-01T10:00:00.000Z"
    }
  ]
}

// chrome.storage.sync
{
  "settings": {
    "theme": "light",
    "maxSnippets": 1000,
    "autoSave": true,
    "keyboardShortcuts": {
      "saveSnippet": "Ctrl+Shift+S",
      "showPopup": "Ctrl+Shift+P"
    }
  }
}
```

### Storage Limits

- **Local Storage:** ~5-10MB per extension
- **Sync Storage:** ~100KB across all synced data
- **Item Size Limit:** ~8KB per individual item
- **Total Items:** No hard limit, but performance degrades with large arrays

## Error Codes

### Background Script Errors

| Error Code | Description | Resolution |
|------------|-------------|------------|
| `Invalid request format` | Malformed message received | Check message structure |
| `Missing or invalid action` | Unknown or missing action | Use valid action types |
| `Missing snippet data` | SAVE_SNIPPET without data | Include data object |
| `Missing snippet ID` | DELETE_SNIPPET without ID | Include snippet ID |
| `Validation failed: [details]` | Data validation errors | Fix validation issues |
| `Storage quota exceeded` | Chrome storage full | Clear old data or reduce usage |

### Content Script Errors

| Error Code | Description | Resolution |
|------------|-------------|------------|
| `Chrome extension API not available` | Extension context lost | Reload extension |
| `No text selected` | Save attempted without selection | Select text first |
| `Extension communication error` | Background script unreachable | Reload extension |

### UI Errors

| Error Code | Description | Resolution |
|------------|-------------|------------|
| `Snippet not found` | Referenced snippet doesn't exist | Refresh snippet list |
| `Failed to copy snippet` | Clipboard access failed | Check permissions |
| `Failed to load snippets` | Storage access failed | Reload extension |

## Best Practices

### Error Handling
```javascript
try {
  const response = await chrome.runtime.sendMessage(message);
  if (!response.success) {
    throw new Error(response.error);
  }
  // Process successful response
} catch (error) {
  if (chrome.runtime.lastError) {
    // Handle extension context errors
    showError('Extension needs to be reloaded');
  } else {
    // Handle other errors
    showError(error.message);
  }
}
```

### Permission Checking
```javascript
// Check if permissions are available
if (!chrome || !chrome.runtime || !chrome.storage) {
  showError('Chrome extension APIs not available');
  return;
}
```

### Memory Management
```javascript
// Clean up event listeners
element.removeEventListener('click', handler);

// Clear large data structures when not needed
snippets.length = 0;
```

This API reference provides comprehensive documentation for all aspects of the Snippets Chrome Extension, enabling developers to understand, extend, and maintain the codebase effectively.

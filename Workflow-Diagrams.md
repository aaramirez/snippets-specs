# Workflow Diagrams: Snippets Chrome Extension

## User Flow Diagrams

### Primary User Workflow

```mermaid
flowchart TD
    A[User opens webpage] --> B[User selects text]
    B --> C[User presses Ctrl+Shift+S]
    C --> D[Content script detects shortcut]
    D --> E[Content script extracts selected text]
    E --> F[Content script sends message to background]
    F --> G[Background validates and processes data]
    G --> H[Background stores snippet in Chrome Storage]
    H --> I[Background sends success response]
    I --> J[Content script shows success notification]
    J --> K[User sees visual feedback on webpage]

    style A fill:#e1f5fe
    style C fill:#fff3e0
    style J fill:#e8f5e8
```

### Snippet Management Workflow

```mermaid
flowchart TD
    A[User clicks extension icon] --> B[Popup opens]
    B --> C[Background loads snippets from storage]
    C --> D[Popup displays snippet list with URL detection]
    D --> E{User Action}

    E -->|Search| F[Filter snippets by search term]
    E -->|Copy| G[Copy snippet to clipboard]
    E -->|URL| H[Open URL in new tab]
    E -->|Edit| I[Open edit interface]
    E -->|Delete| J[Show confirmation dialog]
    E -->|Create| K[Show create snippet form]

    F --> D
    G --> L[Show success feedback]
    H --> M[Open URL in background tab]
    I --> N[Update snippet in storage]
    J --> O[Delete from storage]
    K --> P[Save new snippet with URL detection]

    L --> D
    M --> D
    N --> D
    O --> D
    P --> D

    style A fill:#e1f5fe
    style D fill:#f3e5f5
    style H fill:#2196f3
    style M fill:#2196f3
    style L fill:#e8f5e8
    style O fill:#ffebee
```

### Data Flow Architecture

```mermaid
flowchart LR
    subgraph "Web Page Context"
        A[User Interaction]
        B[Content Script]
        C[Text Selection]
    end

    subgraph "Extension Context"
        D[Background Service Worker]
        E[Chrome Storage API]
        F[Message Passing]
    end

    subgraph "UI Context"
        G[Popup Interface]
        H[Options Page]
    end

    A --> B
    B --> C
    C --> F
    F --> D
    D --> E
    E --> D
    D --> F
    F --> G
    F --> H

    style B fill:#bbdefb
    style D fill:#c8e6c9
    style E fill:#fff3e0
    style G fill:#fce4ec
```

## Component Interaction Diagram

```mermaid
stateDiagram-v2
    [*] --> ExtensionInstalled
    ExtensionInstalled --> ServiceWorkerActive
    ServiceWorkerActive --> ContentScriptInjected

    ContentScriptInjected --> WaitingForUserInput

    WaitingForUserInput --> KeyboardShortcutPressed : Ctrl+Shift+S
    WaitingForUserInput --> ContextMenuClicked : Right-click "Save Snippet"

    KeyboardShortcutPressed --> ExtractSelectedText
    ContextMenuClicked --> ExtractSelectedText

    ExtractSelectedText --> SendToBackground
    SendToBackground --> ValidateData
    ValidateData --> StoreInChromeStorage
    StoreInChromeStorage --> SendSuccessResponse
    SendSuccessResponse --> ShowUserNotification

    WaitingForUserInput --> PopupOpened : Click extension icon
    PopupOpened --> LoadSnippetsFromStorage
    LoadSnippetsFromStorage --> DisplaySnippetList

    DisplaySnippetList --> UserAction : Copy/Edit/Delete
    UserAction --> PerformAction
    PerformAction --> UpdateUI

    ShowUserNotification --> [*]
    UpdateUI --> [*]
```

## Message Passing Sequence

```mermaid
sequenceDiagram
    participant U as User
    participant CS as Content Script
    participant BG as Background Script
    participant ST as Chrome Storage
    participant UI as Popup UI

    U->>CS: Presses Ctrl+Shift+S
    CS->>CS: Extracts selected text
    CS->>BG: chrome.runtime.sendMessage({action: 'SAVE_SNIPPET', data: snippetData})
    BG->>BG: Validates input data
    BG->>ST: chrome.storage.local.get(['snippets'])
    ST-->>BG: Returns existing snippets
    BG->>BG: Adds new snippet to array
    BG->>ST: chrome.storage.local.set({snippets: updatedArray})
    ST-->>BG: Confirms storage
    BG->>CS: Returns {success: true, snippet: newSnippet}
    CS->>U: Shows success notification

    U->>UI: Clicks extension icon
    UI->>BG: chrome.runtime.sendMessage({action: 'GET_SNIPPETS'})
    BG->>ST: chrome.storage.local.get(['snippets'])
    ST-->>BG: Returns snippets array
    BG->>UI: Returns {success: true, snippets: snippetsArray}
    UI->>U: Displays snippet list

    U->>UI: Clicks copy button
    UI->>UI: Calls window.copySnippet(snippetId)
    UI->>UI: Finds snippet in global array
    UI->>UI: navigator.clipboard.writeText(snippet.content)
    UI->>U: Shows copy success message
```

## Extension Lifecycle Flow

```mermaid
flowchart TD
    A[User Installs Extension] --> B[Chrome Validates Manifest]
    B --> C[Service Worker Registers]
    C --> D[Permissions Requested]
    D --> E[Default Settings Created]
    E --> F[Extension Ready]

    F --> G[User Opens Webpage]
    G --> H[Content Script Injected]
    H --> I[Event Listeners Attached]
    I --> J[Waiting for User Input]

    J --> K[Ctrl+Shift+S Pressed]
    K --> L[Text Selection Captured]
    L --> M[Message Sent to Background]
    M --> N[Snippet Validated & Stored]
    N --> O[Success Response Sent]
    O --> P[User Notification Shown]

    J --> Q[Extension Icon Clicked]
    Q --> R[Popup Interface Loads]
    R --> S[Snippets Retrieved from Storage]
    S --> T[UI Rendered with Snippets]

    T --> U[User Interacts with Snippets]
    U --> V[Copy/Edit/Delete Actions]
    V --> W[UI Updates & Feedback]

    style A fill:#e3f2fd
    style F fill:#e8f5e8
    style P fill:#e8f5e8
    style W fill:#e8f5e8
```

## Error Handling Flow

```mermaid
flowchart TD
    A[User Action Initiated] --> B{Action Type}
    B -->|Save Snippet| C[Validate Text Selection]
    B -->|Load Snippets| D[Check Storage Access]
    B -->|Copy to Clipboard| E[Check Clipboard API]

    C --> F{Text Selected?}
    F -->|No| G[Show Warning: No text selected]
    F -->|Yes| H[Send to Background]

    D --> I{Storage Available?}
    I -->|No| J[Show Error: Storage unavailable]
    I -->|Yes| K[Retrieve Snippets]

    E --> L{Clipboard API Available?}
    L -->|No| M[Try document.execCommand Fallback]
    L -->|Yes| N[Use Modern Clipboard API]

    H --> O{Background Response}
    O -->|Success| P[Show Success Notification]
    O -->|Error| Q[Show Error Message]

    K --> R{Data Retrieved?}
    R -->|Success| S[Render Snippet List]
    R -->|Error| T[Show Loading Error]

    M --> U{Fallback Successful?}
    U -->|Yes| V[Show Success]
    U -->|No| W[Show Copy Failed Error]

    N --> X{Clipboard Write Successful?}
    X -->|Yes| V
    X -->|No| W

    style P fill:#e8f5e8
    style V fill:#e8f5e8
    style G fill:#fff3e0
    style J fill:#ffebee
    style T fill:#ffebee
    style W fill:#ffebee
```

## Storage Operation Flow

```mermaid
flowchart TD
    A[Storage Operation Requested] --> B{Operation Type}
    B -->|Save| C[Validate Snippet Data]
    B -->|Load| D[Query Chrome Storage]
    B -->|Delete| E[Validate Snippet ID]
    B -->|Update| F[Validate Update Data]

    C --> G{Check Required Fields}
    G -->|Missing| H[Return Validation Error]
    G -->|Present| I[Generate Unique ID]

    I --> J{Check Title Conflicts}
    J -->|Conflict| K[Append ' (Copy)' to Title]
    J -->|No Conflict| L[Add to Snippets Array]

    L --> M[Update Timestamps]
    M --> N[Save to Chrome Storage]
    N --> O[Return Success Response]

    D --> P{Storage Query Successful?}
    P -->|Yes| Q[Apply Filters if Specified]
    P -->|No| R[Return Storage Error]

    Q --> S{Sorting Required?}
    S -->|Yes| T[Sort by Creation Date]
    S -->|No| U[Return Filtered Results]

    E --> V{Valid Snippet ID?}
    V -->|Invalid| W[Return ID Error]
    V -->|Valid| X[Find Snippet in Array]

    X --> Y{Snippet Found?}
    Y -->|Not Found| Z[Return Not Found Error]
    Y -->|Found| AA[Remove from Array]

    AA --> BB[Save Updated Array]
    BB --> CC[Return Success]

    F --> DD{Valid Update Data?}
    DD -->|Invalid| EE[Return Validation Error]
    DD -->|Valid| FF[Find and Update Snippet]

    FF --> GG[Update Timestamps]
    GG --> HH[Save to Storage]
    HH --> II[Return Success]

    style O fill:#e8f5e8
    style U fill:#e8f5e8
    style CC fill:#e8f5e8
    style II fill:#e8f5e8
    style H fill:#ffebee
    style R fill:#ffebee
    style W fill:#ffebee
    style Z fill:#ffebee
    style EE fill:#ffebee
```

## Performance Optimization Flow

```mermaid
flowchart TD
    A[User Types in Search] --> B[Debounce Timer 300ms]
    B --> C{User Still Typing?}
    C -->|Yes| B
    C -->|No| D[Execute Search Filter]

    D --> E[Filter Snippets Array]
    E --> F{Results Changed?}
    F -->|No| G[Skip UI Update]
    F -->|Yes| H[Update UI with Results]

    H --> I[Virtual Scrolling Check]
    I --> J{Many Results?}
    J -->|Yes| K[Enable Virtual Scrolling]
    J -->|No| L[Render All Results]

    A2[User Opens Popup] --> B2[Load from Cache First]
    B2 --> C2{Cache Valid?}
    C2 -->|Yes| D2[Use Cached Data]
    C2 -->|No| E2[Load from Storage]

    E2 --> F2[Store in Cache]
    F2 --> D2

    D2 --> G2[Apply Current Filters]
    G2 --> H2[Render UI]

    A3[User Copies Snippet] --> B3[Use Modern Clipboard API]
    B3 --> C3{API Available?}
    C3 -->|Yes| D3[Copy with Modern API]
    C3 -->|No| E3[Use Fallback Method]

    D3 --> F3[Show Success Feedback]
    E3 --> G3{Text Copied?}
    G3 -->|Yes| F3
    G3 -->|No| H3[Show Error Feedback]

    style F3 fill:#e8f5e8
    style G fill:#e8f5e8
    style H2 fill:#e8f5e8
```

## Security & Permission Flow

```mermaid
flowchart TD
    A[Extension Installs] --> B[Manifest Validation]
    B --> C[Permission Declaration Check]
    C --> D{All Permissions Declared?}
    D -->|No| E[Installation Fails]
    D -->|Yes| F[Permission Request Dialog]

    F --> G{User Grants Permissions?}
    G -->|No| H[Extension Disabled]
    G -->|Yes| I[Extension Activates]

    I --> J[Service Worker Starts]
    J --> K[Content Scripts Ready]
    K --> L[Normal Operation]

    L --> M[User Performs Action]
    M --> N{Action Requires Permission?}
    N -->|Yes| O[Check Permission Status]
    N -->|No| P[Execute Action]

    O --> Q{Permission Granted?}
    Q -->|Yes| P
    Q -->|No| R[Request Permission]

    R --> S{User Grants?}
    S -->|Yes| P
    S -->|No| T[Show Permission Error]

    P --> U[Action Completes Successfully]
    T --> V[Action Fails Gracefully]

    style I fill:#e8f5e8
    style L fill:#e8f5e8
    style U fill:#e8f5e8
    style E fill:#ffebee
    style H fill:#ffebee
    style V fill:#ffebee
```

## Development Workflow

```mermaid
flowchart TD
    A[Developer Makes Changes] --> B[Edit Source Files]
    B --> C{Run Tests?}
    C -->|Yes| D[npm test]
    C -->|No| E[Skip Tests]

    D --> F{Tests Pass?}
    F -->|No| G[Fix Test Failures]
    F -->|Yes| H[Continue to Build]

    G --> D
    E --> H

    H --> I[npm run build]
    I --> J{Build Successful?}
    J -->|No| K[Fix Build Errors]
    J -->|Yes| L[Extension Built]

    K --> I

    L --> M[Load Extension in Chrome]
    M --> N[Test Functionality]
    N --> O{Issues Found?}
    O -->|Yes| P[Debug and Fix]
    O -->|No| Q[Commit Changes]

    P --> B
    Q --> R[Push to Repository]

    style Q fill:#e8f5e8
    style R fill:#e8f5e8
    style G fill:#ffebee
    style K fill:#ffebee
    style P fill:#ffebee
```

These diagrams provide a comprehensive visual representation of how the Snippets Chrome Extension works, from user interactions to internal data flows and development processes.

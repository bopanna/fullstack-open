# Exercise 0.6 – New Note in SPA Diagram

```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: User types a new note and clicks "Save" (handled by SPA JS)

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    server-->>browser: 201 Created (JSON response)
    deactivate server

    Note right of browser: Browser updates UI using DOM (no page reload)

    Note right of browser: JS adds new note to local state and re-renders note list instantly

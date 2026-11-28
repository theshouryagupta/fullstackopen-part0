'''mermaid
sequenceDiagram
    participant browser
    participant server


    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    Note right of browser: BODY: {content: "hello", date: "2026-11-28T20:29:57.442Z"}
    activate server
    server->>browser: {message: "note created"}
    deactivate server


'''

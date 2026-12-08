```mermaid
sequenceDiagram
    participant user
    participant browser
    participant server

    user->>browser: Type the new note into the input field
    user->>browser: Submit the form using the save button

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    Note right of server: Server receives note data and saves it
    server-->>browser: {"message":"note created"}
    deactivate server

    Note left of server: Server notifies the note was created HTTP 201

    Note right of browser: The browser updates the notes without reloading dynamically
    
    browser->>browser: appends new note

```

# Workflow to create product

```mermaid
sequenceDiagram
    participant web as Web Browser
    participant blog as Ad Service
    participant account as Account Service
    participant mail as Mail Service
    participant sql as Database
    participant file as Storage

    Note over web,file: The user must be logged in to submit blog posts
    web->>+account: Logs in using credentials
    Note right of web: POST /auth/login<br/>{"username",<br/>"password"}
    account->>sql: Query stored accounts
    sql->>account: Respond with query result

    alt Credentials not found
        account->>web: Invalid credentials
    else Credentials found
        account->>-web: Successfully logged in

        Note over web,file: When the user is authenticated, they can now submit new posts
        web->>+blog: Submit new post
        blog->>sql: Store post data

        par Notifications
            blog--)mail: Send mail to blog subscribers
            blog--)sql: Store in-site notifications
        and Response
            blog-->>-web: Successfully posted
        end
    end
```


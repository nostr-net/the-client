# Rust Rewrite Plan: Nostr Slack Alternative
## Using Dioxus + rust-nostr

**Date**: 2025-11-11
**Target**: Full Flotilla-equivalent in Rust
**Timeline**: 20-24 weeks (5-6 months)
**Status**: Detailed Implementation Plan

---

## ⚠️ CRITICAL DISCOVERY: NIP-29 Gap

### The Problem

**rust-nostr does NOT support NIP-29 (relay-based groups)** - which is the CORE of Flotilla's channel functionality.

### Confirmed rust-nostr Support

✅ **Supported**:
- NIP-01: Basic protocol
- NIP-02: Contacts
- NIP-05: DNS verification
- NIP-07: window.nostr
- NIP-10: Threading
- NIP-17: Private DMs ✅
- NIP-19: Bech32 encoding
- NIP-25: Reactions
- NIP-42: Client auth ✅
- NIP-44: Encryption
- NIP-46: Nostr Connect
- NIP-51: Lists
- NIP-56: Reporting
- NIP-57: Zaps
- NIP-94: File metadata
- NIP-96: HTTP file storage ✅
- NIP-98: HTTP auth
- **Blossom protocol** ✅

❌ **NOT Supported**:
- **NIP-29: Relay-based groups** ❌ **CRITICAL GAP**
- NIP-28: Public chat (could use as alternative)
- NIP-52: Calendar events
- NIP-72: Moderated communities

### Impact on Timeline

Without NIP-29 support, we must:

**Option A**: Implement NIP-29 ourselves (add 4-6 weeks)
**Option B**: Use NIP-28 public chat instead (different architecture)
**Option C**: Contribute NIP-29 to rust-nostr first (add 8+ weeks)

**Recommended**: Option A - implement NIP-29 on top of rust-nostr

---

## Architecture Overview

### Technology Stack

```rust
// Core Framework
dioxus = "0.6"              // Cross-platform UI
dioxus-router = "0.6"       // Routing
dioxus-signals = "0.6"      // State management

// Nostr
nostr-sdk = "0.39"          // Nostr client library
nostr = "0.39"              // Core protocol types
nostr-blossom = "latest"    // File storage

// Storage
sqlx = "0.8"                // Database (SQLite)
indexeddb = "0.5"           // Web storage (WASM)

// Serialization
serde = "1.0"
serde_json = "1.0"

// Async Runtime
tokio = { version = "1", features = ["full"] }

// Platform-specific
[target.'cfg(target_arch = "wasm32")']
web-sys = "0.3"
wasm-bindgen = "0.2"
gloo = "0.11"               // Web utilities

[target.'cfg(not(target_arch = "wasm32"))']
tauri = "2.0"               // Desktop wrapper (optional)
```

### Project Structure

```
nostr-slack-client/
├── Cargo.toml
├── src/
│   ├── main.rs                     // Entry point
│   ├── app.rs                      // Root Dioxus component
│   │
│   ├── nostr/                      // Nostr protocol layer
│   │   ├── mod.rs
│   │   ├── client.rs              // Nostr client wrapper
│   │   ├── events.rs              // Event types & builders
│   │   ├── nip29.rs               // ⚠️ NIP-29 implementation (custom)
│   │   ├── nip17.rs               // DM handling
│   │   ├── filters.rs             // Event filtering
│   │   └── relays.rs              // Relay management
│   │
│   ├── storage/                    // Data persistence
│   │   ├── mod.rs
│   │   ├── db.rs                  // SQLite abstraction
│   │   ├── web_storage.rs         // IndexedDB (WASM)
│   │   ├── schema.rs              // Database schema
│   │   └── cache.rs               // In-memory cache
│   │
│   ├── state/                      // Global state management
│   │   ├── mod.rs
│   │   ├── app_state.rs           // Application state
│   │   ├── auth.rs                // Authentication state
│   │   ├── channels.rs            // Channel state
│   │   ├── messages.rs            // Message state
│   │   └── search.rs              // Search state
│   │
│   ├── components/                 // Reusable UI components
│   │   ├── mod.rs
│   │   ├── layout/
│   │   │   ├── app_layout.rs     // 3-column layout
│   │   │   ├── sidebar.rs        // Left sidebar
│   │   │   └── thread_panel.rs   // Right thread panel
│   │   ├── channels/
│   │   │   ├── channel_list.rs
│   │   │   ├── channel_header.rs
│   │   │   └── channel_create.rs
│   │   ├── messages/
│   │   │   ├── message_list.rs
│   │   │   ├── message.rs
│   │   │   ├── message_group.rs
│   │   │   └── composer.rs
│   │   ├── search/
│   │   │   ├── search_modal.rs
│   │   │   └── search_filters.rs
│   │   └── common/
│   │       ├── button.rs
│   │       ├── input.rs
│   │       └── modal.rs
│   │
│   ├── pages/                      // Top-level pages/routes
│   │   ├── mod.rs
│   │   ├── home.rs
│   │   ├── login.rs
│   │   ├── channel.rs
│   │   └── dms.rs
│   │
│   └── utils/                      // Utilities
│       ├── mod.rs
│       ├── crypto.rs              // Encryption helpers
│       ├── formatting.rs          // Markdown, etc.
│       └── keyboard.rs            // Keyboard shortcuts
│
├── assets/                         // Static assets
│   ├── styles.css
│   └── icons/
│
└── tests/                          // Integration tests
    ├── nostr_tests.rs
    └── ui_tests.rs
```

---

## Phase-by-Phase Implementation Plan

### Phase 0: Foundation & NIP-29 Implementation (Weeks 1-6)

**This is the most critical phase** - building what rust-nostr doesn't provide.

#### Week 1-2: Project Setup & Architecture

**Tasks**:
- [ ] Initialize Cargo workspace
- [ ] Set up Dioxus project structure
- [ ] Configure build for web (WASM) + desktop
- [ ] Set up SQLite schema
- [ ] Create IndexedDB abstraction for web
- [ ] Set up testing infrastructure
- [ ] CI/CD pipeline (GitHub Actions)

**Deliverables**:
- Working "Hello World" Dioxus app
- Compiles to web (WASM) and desktop
- Database migrations working

**Key Files**:
```rust
// src/main.rs
use dioxus::prelude::*;

fn main() {
    launch(App);
}

fn App() -> Element {
    rsx! {
        h1 { "Nostr Slack Client" }
    }
}
```

#### Week 3-4: NIP-29 Implementation ⚠️ **CRITICAL**

**What NIP-29 Provides** (that we must implement):
```rust
// Event kinds
const ROOM_META: u16 = 39000;
const ROOM_MEMBERS: u16 = 39001;
const ROOM_ADMINS: u16 = 39002;
const ROOM_JOIN: u16 = 39003;
const ROOM_LEAVE: u16 = 39004;
const ROOM_ADD_MEMBER: u16 = 39005;
const ROOM_REMOVE_MEMBER: u16 = 39006;
const ROOM_DELETE: u16 = 39007;
const MESSAGE: u16 = 42;

// Core types
pub struct Room {
    pub relay_url: String,
    pub room_id: String,      // 'h' tag
    pub metadata: RoomMetadata,
    pub members: Vec<PublicKey>,
    pub admins: Vec<PublicKey>,
}

pub struct RoomMetadata {
    pub name: String,
    pub about: Option<String>,
    pub picture: Option<String>,
    pub closed: bool,         // Read-only
    pub private: bool,        // Invite-only
    pub restricted: bool,     // Approval required
    pub hidden: bool,         // Unlisted
}
```

**Tasks**:
- [ ] Define NIP-29 event kinds
- [ ] Implement Room types and builders
- [ ] Create RoomManager (create, join, leave, invite)
- [ ] Implement room metadata handling
- [ ] Implement member/admin management
- [ ] Add room permission checks
- [ ] Write comprehensive tests

**Implementation** (`src/nostr/nip29.rs`):
```rust
use nostr_sdk::prelude::*;

pub struct Nip29Manager {
    client: Client,
}

impl Nip29Manager {
    pub async fn create_room(
        &self,
        relay_url: &str,
        room_id: &str,
        metadata: RoomMetadata,
    ) -> Result<(), Error> {
        // Create ROOM_META event
        let event = EventBuilder::new(
            Kind::from(39000),
            metadata.to_json(),
            vec![Tag::custom(TagKind::Custom("h".into()), vec![room_id])]
        ).sign_with_keys(&self.client.keys())?;

        // Publish to specific relay
        self.client.send_event_to(vec![relay_url], event).await?;
        Ok(())
    }

    pub async fn join_room(
        &self,
        relay_url: &str,
        room_id: &str,
    ) -> Result<(), Error> {
        // Create ROOM_JOIN event (kind 39003)
        let event = EventBuilder::new(
            Kind::from(39003),
            "",
            vec![Tag::custom(TagKind::Custom("h".into()), vec![room_id])]
        ).sign_with_keys(&self.client.keys())?;

        self.client.send_event_to(vec![relay_url], event).await?;
        Ok(())
    }

    pub async fn send_message(
        &self,
        relay_url: &str,
        room_id: &str,
        content: &str,
    ) -> Result<EventId, Error> {
        // Create MESSAGE event (kind 42)
        let event = EventBuilder::new(
            Kind::from(42),
            content,
            vec![Tag::custom(TagKind::Custom("h".into()), vec![room_id])]
        ).sign_with_keys(&self.client.keys())?;

        let event_id = event.id;
        self.client.send_event_to(vec![relay_url], event).await?;
        Ok(event_id)
    }

    pub async fn get_room_members(
        &self,
        relay_url: &str,
        room_id: &str,
    ) -> Result<Vec<PublicKey>, Error> {
        // Query ROOM_MEMBERS event (kind 39001)
        let filter = Filter::new()
            .kind(Kind::from(39001))
            .custom_tag(SingleLetterTag::from_char('h').unwrap(), vec![room_id]);

        let events = self.client.database().query(vec![filter]).await?;

        // Parse 'p' tags for members
        let members = events.into_iter()
            .flat_map(|e| e.tags)
            .filter_map(|t| match t {
                Tag::PublicKey { public_key, .. } => Some(public_key),
                _ => None,
            })
            .collect();

        Ok(members)
    }
}
```

**Tests** (`tests/nip29_tests.rs`):
```rust
#[tokio::test]
async fn test_room_creation() {
    let manager = Nip29Manager::new_test();

    let metadata = RoomMetadata {
        name: "Test Room".into(),
        about: Some("A test room".into()),
        picture: None,
        closed: false,
        private: false,
        restricted: false,
        hidden: false,
    };

    let result = manager.create_room(
        "wss://relay.test.com",
        "test-room-123",
        metadata,
    ).await;

    assert!(result.is_ok());
}

#[tokio::test]
async fn test_send_message() {
    let manager = Nip29Manager::new_test();

    let event_id = manager.send_message(
        "wss://relay.test.com",
        "test-room-123",
        "Hello, world!",
    ).await.unwrap();

    assert_ne!(event_id, EventId::all_zeros());
}
```

**Effort**: 2 weeks (80 hours)

#### Week 5-6: Nostr Client Integration

**Tasks**:
- [ ] Wrap rust-nostr Client with our abstractions
- [ ] Implement relay connection management
- [ ] Add event subscription system
- [ ] Implement NIP-17 DM handling
- [ ] Add NIP-42 authentication
- [ ] Implement event caching strategy
- [ ] Add reconnection logic

**Key Implementation** (`src/nostr/client.rs`):
```rust
use nostr_sdk::prelude::*;
use std::sync::Arc;
use tokio::sync::RwLock;

pub struct NostrClient {
    client: Client,
    nip29: Arc<Nip29Manager>,
    cache: Arc<RwLock<EventCache>>,
}

impl NostrClient {
    pub async fn new(database_path: Option<&str>) -> Result<Self, Error> {
        let keys = Keys::generate();

        let database = if let Some(path) = database_path {
            NostrDatabase::sqlite(path).await?
        } else {
            NostrDatabase::custom(Box::new(InMemoryDatabase::default()))
        };

        let client = Client::builder()
            .database(database)
            .signer(keys.clone())
            .build();

        Ok(Self {
            client: client.clone(),
            nip29: Arc::new(Nip29Manager::new(client)),
            cache: Arc::new(RwLock::new(EventCache::new())),
        })
    }

    pub async fn connect_relays(&self, relays: &[&str]) -> Result<(), Error> {
        for relay in relays {
            self.client.add_relay(*relay).await?;
        }
        self.client.connect().await;
        Ok(())
    }

    pub async fn subscribe_to_room(&self, relay_url: &str, room_id: &str) -> Result<(), Error> {
        let filter = Filter::new()
            .kind(Kind::from(42))  // Messages
            .custom_tag(SingleLetterTag::from_char('h').unwrap(), vec![room_id])
            .since(Timestamp::now() - Duration::from_secs(86400)); // Last 24h

        self.client.subscribe(vec![filter], None).await?;
        Ok(())
    }
}
```

**Effort**: 2 weeks (80 hours)

**Phase 0 Total**: 6 weeks, ~240 hours

---

### Phase 1: Core State Management (Weeks 7-10)

#### Week 7-8: Dioxus Signals & Global State

**Tasks**:
- [ ] Design global state architecture
- [ ] Implement AppState with Signals
- [ ] Create reactive stores for channels, messages, users
- [ ] Implement state persistence (save/load)
- [ ] Add state synchronization with Nostr events

**Architecture** (`src/state/app_state.rs`):
```rust
use dioxus::prelude::*;
use std::collections::HashMap;

#[derive(Clone, Copy)]
pub struct AppState {
    pub user: Signal<Option<User>>,
    pub channels: Signal<HashMap<String, Channel>>,
    pub messages: Signal<HashMap<String, Vec<Message>>>,
    pub current_channel: Signal<Option<String>>,
    pub search_query: Signal<String>,
}

impl AppState {
    pub fn new() -> Self {
        Self {
            user: Signal::new(None),
            channels: Signal::new(HashMap::new()),
            messages: Signal::new(HashMap::new()),
            current_channel: Signal::new(None),
            search_query: Signal::new(String::new()),
        }
    }

    pub fn add_channel(&self, channel: Channel) {
        let mut channels = self.channels.write();
        channels.insert(channel.id.clone(), channel);
    }

    pub fn add_message(&self, channel_id: &str, message: Message) {
        let mut messages = self.messages.write();
        messages.entry(channel_id.to_string())
            .or_insert_with(Vec::new)
            .push(message);
    }

    pub fn get_current_messages(&self) -> Vec<Message> {
        let current = self.current_channel.read();
        let messages = self.messages.read();

        current.as_ref()
            .and_then(|id| messages.get(id))
            .cloned()
            .unwrap_or_default()
    }
}

// Context provider
pub fn use_app_state() -> AppState {
    use_context::<AppState>()
}
```

**Root App Setup** (`src/app.rs`):
```rust
pub fn App() -> Element {
    let state = use_context_provider(|| AppState::new());
    let nostr = use_context_provider(|| NostrClient::new(None));

    // Background task: sync Nostr events to state
    use_coroutine(|_| async move {
        loop {
            // Poll for new events
            if let Some(event) = nostr.poll_event().await {
                match event.kind.as_u16() {
                    42 => {
                        // New message
                        let msg = Message::from_event(&event);
                        state.add_message(&msg.channel_id, msg);
                    }
                    39000 => {
                        // Room metadata
                        let channel = Channel::from_event(&event);
                        state.add_channel(channel);
                    }
                    _ => {}
                }
            }
        }
    });

    rsx! {
        Router::<Route> {}
    }
}
```

#### Week 9-10: Database Integration

**Tasks**:
- [ ] Define SQLite schema for channels, messages, users
- [ ] Implement database layer (CRUD operations)
- [ ] Add migrations system
- [ ] Implement IndexedDB wrapper for web
- [ ] Add database <-> state synchronization
- [ ] Write query optimizations (indexes)

**Schema** (`src/storage/schema.rs`):
```sql
CREATE TABLE channels (
    id TEXT PRIMARY KEY,
    relay_url TEXT NOT NULL,
    room_id TEXT NOT NULL,
    name TEXT NOT NULL,
    about TEXT,
    picture TEXT,
    closed BOOLEAN DEFAULT 0,
    private BOOLEAN DEFAULT 0,
    created_at INTEGER NOT NULL,
    UNIQUE(relay_url, room_id)
);

CREATE TABLE messages (
    id TEXT PRIMARY KEY,
    channel_id TEXT NOT NULL,
    author TEXT NOT NULL,
    content TEXT NOT NULL,
    created_at INTEGER NOT NULL,
    reply_to TEXT,
    FOREIGN KEY(channel_id) REFERENCES channels(id)
);

CREATE INDEX idx_messages_channel ON messages(channel_id, created_at DESC);
CREATE INDEX idx_messages_author ON messages(author);

CREATE TABLE users (
    pubkey TEXT PRIMARY KEY,
    name TEXT,
    about TEXT,
    picture TEXT,
    nip05 TEXT,
    updated_at INTEGER
);

CREATE TABLE drafts (
    channel_id TEXT PRIMARY KEY,
    content TEXT NOT NULL,
    updated_at INTEGER NOT NULL
);
```

**Phase 1 Total**: 4 weeks, ~160 hours

---

### Phase 2: UI Components (Weeks 11-16)

#### Week 11-12: Layout & Navigation

**Tasks**:
- [ ] Create 3-column Slack-like layout
- [ ] Implement responsive breakpoints
- [ ] Build sidebar with channel list
- [ ] Add workspace switcher
- [ ] Implement routing (react-router equivalent)
- [ ] Add keyboard navigation (arrow keys)

**Layout Component** (`src/components/layout/app_layout.rs`):
```rust
pub fn AppLayout() -> Element {
    let state = use_app_state();
    let show_thread = use_signal(|| false);

    rsx! {
        div { class: "app-layout",
            // Left sidebar
            Sidebar {}

            // Main content
            div { class: "main-content",
                ChannelHeader {}
                MessageList {}
                MessageComposer {}
            }

            // Right thread panel (conditional)
            if show_thread() {
                ThreadPanel {}
            }
        }
    }
}
```

#### Week 13-14: Message Display

**Tasks**:
- [ ] Build Message component
- [ ] Implement message grouping (same user < 5min apart)
- [ ] Add hover actions (react, reply, more)
- [ ] Implement reactions display
- [ ] Add @mention highlighting
- [ ] Build thread indicator/link
- [ ] Add timestamp formatting
- [ ] Implement virtual scrolling (for performance)

**Message Component** (`src/components/messages/message.rs`):
```rust
#[component]
pub fn Message(
    message: Message,
    show_avatar: bool,
    is_grouped: bool,
) -> Element {
    let state = use_app_state();
    let hovered = use_signal(|| false);

    rsx! {
        div {
            class: "message",
            class: if is_grouped { "grouped" } else { "" },
            onmouseenter: move |_| hovered.set(true),
            onmouseleave: move |_| hovered.set(false),

            if show_avatar {
                Avatar { user: message.author }
            }

            div { class: "message-content",
                if !is_grouped {
                    div { class: "message-header",
                        span { class: "author", "{message.author.name}" }
                        span { class: "timestamp", "{message.timestamp}" }
                    }
                }

                div { class: "message-body",
                    dangerous_inner_html: render_markdown(&message.content)
                }

                if !message.reactions.is_empty() {
                    ReactionSummary { reactions: message.reactions }
                }
            }

            if hovered() {
                MessageActions { message: message }
            }
        }
    }
}
```

#### Week 15-16: Message Composer & Threading

**Tasks**:
- [ ] Build rich text composer
- [ ] Add markdown preview toggle
- [ ] Implement @-mention autocomplete
- [ ] Add #-channel autocomplete
- [ ] Implement emoji picker
- [ ] Add file upload with progress
- [ ] Build thread view
- [ ] Implement reply UI

**Composer** (`src/components/messages/composer.rs`):
```rust
pub fn MessageComposer() -> Element {
    let state = use_app_state();
    let nostr = use_context::<NostrClient>();
    let content = use_signal(|| String::new());
    let uploading = use_signal(|| false);

    let send_message = move |_| {
        let content_str = content();
        let channel_id = state.current_channel.read().clone();

        if let Some(channel_id) = channel_id {
            spawn(async move {
                nostr.send_message(&channel_id, &content_str).await.ok();
                content.set(String::new());
            });
        }
    };

    rsx! {
        div { class: "composer",
            textarea {
                value: "{content}",
                oninput: move |e| content.set(e.value()),
                onkeydown: move |e| {
                    if e.key() == Key::Enter && !e.shift_key() {
                        e.prevent_default();
                        send_message(());
                    }
                },
                placeholder: "Type a message..."
            }

            div { class: "composer-actions",
                button { onclick: |_| {}, "😀" }  // Emoji picker
                button { onclick: |_| {}, "📎" }  // File upload
                button { onclick: send_message, "Send" }
            }
        }
    }
}
```

**Phase 2 Total**: 6 weeks, ~240 hours

---

### Phase 3: Advanced Features (Weeks 17-20)

#### Week 17-18: Search Implementation

**Tasks**:
- [ ] Implement client-side search with tantivy (Rust FTS)
- [ ] Build search modal UI
- [ ] Add filters (channel, user, date, has files)
- [ ] Implement keyboard shortcuts (Cmd+F, Cmd+K)
- [ ] Add search result highlighting
- [ ] Implement "jump to message" from search
- [ ] Optimize search performance (indexing)

**Search** (`src/state/search.rs`):
```rust
use tantivy::*;

pub struct SearchIndex {
    index: Index,
    reader: IndexReader,
}

impl SearchIndex {
    pub fn new() -> Result<Self, TantivyError> {
        let schema = schema_builder()
            .add_text_field("content", TEXT | STORED)
            .add_text_field("author", STRING)
            .add_text_field("channel", STRING)
            .add_date_field("timestamp", INDEXED)
            .build();

        let index = Index::create_in_ram(schema);
        let reader = index.reader()?;

        Ok(Self { index, reader })
    }

    pub fn add_message(&mut self, message: &Message) -> Result<(), TantivyError> {
        let mut writer = self.index.writer(50_000_000)?;

        writer.add_document(doc!(
            self.index.schema().get_field("content").unwrap() => message.content.clone(),
            self.index.schema().get_field("author").unwrap() => message.author.to_string(),
            self.index.schema().get_field("channel").unwrap() => message.channel_id.clone(),
            self.index.schema().get_field("timestamp").unwrap() => message.timestamp,
        ))?;

        writer.commit()?;
        Ok(())
    }

    pub fn search(&self, query: &str, filters: SearchFilters) -> Vec<Message> {
        let searcher = self.reader.searcher();

        let query_parser = QueryParser::for_index(&self.index, vec![
            self.index.schema().get_field("content").unwrap()
        ]);

        let query = query_parser.parse_query(query).unwrap();

        let top_docs = searcher.search(&query, &TopDocs::with_limit(100)).unwrap();

        // Convert to messages...
        vec![]
    }
}
```

#### Week 19-20: File Upload & Polish

**Tasks**:
- [ ] Integrate Blossom client
- [ ] Implement file upload UI (drag-drop, progress)
- [ ] Add image preview/compression
- [ ] Implement file encryption for private channels
- [ ] Add markdown rendering improvements
- [ ] Implement draft auto-save
- [ ] Add unread message badges
- [ ] Performance optimizations

**File Upload** (`src/utils/files.rs`):
```rust
use nostr_blossom::Client as BlossomClient;

pub async fn upload_file(
    blossom_server: &str,
    file_data: Vec<u8>,
    mime_type: &str,
    auth_event: Event,
) -> Result<String, Error> {
    let client = BlossomClient::new(blossom_server);

    let blob = client.upload(
        file_data,
        mime_type,
        Some(auth_event),
    ).await?;

    Ok(blob.url)
}
```

**Phase 3 Total**: 4 weeks, ~160 hours

---

### Phase 4: Cross-Platform & Polish (Weeks 21-24)

#### Week 21-22: Platform Builds

**Tasks**:
- [ ] Optimize WASM build size
- [ ] Set up Tauri for desktop (Windows, macOS, Linux)
- [ ] Test on all platforms
- [ ] Fix platform-specific bugs
- [ ] Add platform-specific features (notifications, tray icon)

**Tauri Config** (`src-tauri/tauri.conf.json`):
```json
{
  "build": {
    "beforeDevCommand": "trunk serve",
    "beforeBuildCommand": "trunk build --release",
    "devPath": "http://localhost:8080",
    "distDir": "../dist"
  },
  "package": {
    "productName": "Nostr Slack",
    "version": "0.1.0"
  },
  "tauri": {
    "allowlist": {
      "all": false,
      "fs": {
        "all": true,
        "scope": ["$APPDATA/*"]
      }
    },
    "windows": [
      {
        "title": "Nostr Slack",
        "width": 1200,
        "height": 800
      }
    ]
  }
}
```

#### Week 23-24: Testing, Documentation, Deployment

**Tasks**:
- [ ] Write integration tests
- [ ] Add E2E tests (headless browser)
- [ ] Performance testing (1000+ messages)
- [ ] Security audit (key management, encryption)
- [ ] Write user documentation
- [ ] Write developer documentation
- [ ] Set up CI/CD for releases
- [ ] Deploy web version
- [ ] Publish desktop builds

**Phase 4 Total**: 4 weeks, ~160 hours

---

## Total Timeline Summary

| Phase | Duration | Key Deliverables |
|-------|----------|------------------|
| Phase 0 | 6 weeks | NIP-29 impl, Nostr client, project foundation |
| Phase 1 | 4 weeks | State management, database integration |
| Phase 2 | 6 weeks | UI components, layout, messaging |
| Phase 3 | 4 weeks | Search, file uploads, polish |
| Phase 4 | 4 weeks | Cross-platform, testing, deployment |
| **TOTAL** | **24 weeks** | **Production-ready app** |

**Total Effort**: ~960 hours (~6 months with 1 developer)

---

## Resource Requirements

### Team

**Option A: 1 Senior Rust Developer** (Recommended)
- Timeline: 24 weeks
- Skills: Rust, async/await, Dioxus, Nostr protocol
- Cost: ~$120-150k (24 weeks @ $1250/week)

**Option B: 2 Mid-Level Rust Developers**
- Timeline: 16-18 weeks (parallel work)
- Skills: Rust, systems programming
- Cost: ~$128-144k (16-18 weeks × 2 devs @ $800/week)

**Option C: 1 Senior + 1 Junior**
- Timeline: 20 weeks
- Skills: Senior leads architecture, junior implements
- Cost: ~$110-130k

### Infrastructure

**Development**:
- GitHub repo
- CI/CD (GitHub Actions - free)
- Test relays (free public relays)

**Production**:
- Web hosting: $20-50/month (Vercel, Netlify)
- Relay hosting: $50-100/month (VPS)
- Blossom server: $20-50/month (S3 or similar)
- Monitoring: $20/month (Sentry)

**Total**: $110-220/month

---

## Critical Risks & Mitigations

### Risk 1: NIP-29 Implementation Complexity ⚠️ **HIGH**

**Problem**: NIP-29 is complex, and we're implementing from scratch

**Mitigation**:
- Study Flotilla's implementation as reference
- Start with minimal NIP-29 subset (create room, join, send message)
- Add advanced features (permissions, invites) iteratively
- Extensive testing against real NIP-29 relays

**Contingency**: If NIP-29 proves too complex (>6 weeks), pivot to NIP-28 (public chat) which rust-nostr may support better

### Risk 2: rust-nostr API Instability ⚠️ **MEDIUM**

**Problem**: rust-nostr is in ALPHA, API changes expected

**Mitigation**:
- Pin specific rust-nostr version in Cargo.toml
- Wrap rust-nostr in our own abstractions
- Monitor upstream changes
- Budget 1 week for API migration if needed

### Risk 3: Dioxus Maturity ⚠️ **MEDIUM**

**Problem**: Dioxus 0.6 is newer, fewer resources than React/Svelte

**Mitigation**:
- Start with simple components, validate early
- Active Dioxus Discord for support
- Keep components simple (avoid advanced patterns)
- Budget 2 weeks for learning curve

### Risk 4: WASM Performance ⚠️ **LOW**

**Problem**: Large message lists may be slow in WASM

**Mitigation**:
- Implement virtual scrolling from start
- Pagination (load 100 messages at a time)
- Message pruning (keep last 1000 in memory)
- Profile early, optimize hot paths

### Risk 5: Cross-Platform Differences ⚠️ **MEDIUM**

**Problem**: Storage, crypto, file access differ on web vs. desktop

**Mitigation**:
- Abstract platform differences behind traits
- Test both platforms continuously
- Use feature flags for platform-specific code
- Tauri provides unified APIs where possible

---

## Decision Points

### Month 1 (After Phase 0, Week 6)

**Question**: Is NIP-29 implementation working?

**Success Criteria**:
- Can create rooms ✅
- Can send/receive messages ✅
- Can manage members ✅
- Works with at least 2 public NIP-29 relays ✅

**If NO**: Pivot to NIP-28 or contribute to rust-nostr

### Month 3 (After Phase 2, Week 16)

**Question**: Is the UI/UX competitive with Slack?

**Success Criteria**:
- 3-column layout feels natural ✅
- Messaging is smooth (<100ms latency) ✅
- Thread navigation works well ✅
- Early user testing positive ✅

**If NO**: Allocate +2 weeks for UX iteration

### Month 5 (After Phase 3, Week 20)

**Question**: Is search performant enough?

**Success Criteria**:
- Search <500ms on 10,000 messages ✅
- Filters work correctly ✅
- Results are relevant ✅

**If NO**: Consider server-side search or relay indexing

---

## Comparison: Rust Rewrite vs. Fork Flotilla

| Factor | Rust Rewrite | Fork Flotilla |
|--------|--------------|---------------|
| **Timeline** | 24 weeks (6 months) | 4-5 weeks |
| **Effort** | ~960 hours | ~200 hours |
| **Cost** | $120-150k | $20-30k |
| **Risk** | High (NIP-29, Dioxus, WASM) | Very Low |
| **NIP-29 Support** | ❌ Must implement ourselves | ✅ Complete |
| **Performance** | Better (native/WASM) | Good (Svelte) |
| **Type Safety** | Excellent (Rust) | Good (TypeScript) |
| **Mobile** | Desktop only initially | iOS/Android day 1 |
| **Search** | Native FTS (tantivy) | Client-side (Fuse.js) |
| **Maintenance** | Maintain everything | Leverage Welshman |
| **Community** | None (greenfield) | Existing (Flotilla) |

---

## Recommendation

### When to Choose Rust Rewrite:

✅ You have 6+ months timeline
✅ You have $120k+ budget
✅ You have experienced Rust developers
✅ You need maximum performance (10k+ users)
✅ You want full control over architecture
✅ You're willing to implement NIP-29 yourself
✅ Native desktop is more important than mobile
✅ You want to contribute to rust-nostr ecosystem

### When to Choose Flotilla Fork:

✅ You need it in 1 month
✅ You have $20-30k budget
✅ You want low risk
✅ You need mobile (iOS/Android) day 1
✅ You want to leverage existing ecosystem
✅ NIP-29 support is critical and you don't want to implement it

---

## Conclusion

Building in Rust + Dioxus + rust-nostr is **technically superior** but requires:
- **6x more time** (24 weeks vs. 4 weeks)
- **5x more cost** ($120k vs. $20k)
- **Implementing NIP-29 yourself** (4-6 weeks of complex work)
- **Higher risk** (new stack, API instability)

**If you choose this path**, the plan above provides a detailed roadmap. The critical success factor is **Phase 0** - getting NIP-29 working. If that succeeds, the rest is straightforward Rust/Dioxus development.

**Alternative**: Fork Flotilla now, ship in 1 month, then migrate to Rust later if needed. This validates the product faster with less risk.

---

**Plan Version**: 1.0
**Last Updated**: 2025-11-11
**Status**: Ready for Review & Decision

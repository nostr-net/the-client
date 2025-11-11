# Product Requirements Document: Nostr-Based Slack Alternative

## Executive Summary

This document outlines the requirements and technical approach for building a **decentralized, Slack-like collaboration platform** on the Nostr protocol. The platform will enable fluid communities to communicate through channels, share files, create threads, and collaborate in a censorship-resistant, user-controlled environment.

**Key Differentiators:**
- Fully decentralized with no single point of failure
- User owns their identity and data
- Cross-platform (Web, Desktop, Mobile)
- Open protocol enabling interoperability
- Privacy-first with end-to-end encryption
- No vendor lock-in

**Target Users:**
- Decentralized communities (DAOs, open source projects)
- Privacy-conscious teams
- Remote-first organizations
- Crypto/Bitcoin communities
- Censorship-resistant activists
- Developer communities

---

## 1. Vision & Goals

### Vision Statement
*"Create a decentralized collaboration platform that combines Slack's intuitive UX with Nostr's censorship resistance and user sovereignty, enabling fluid communities to communicate and collaborate without platform risk."*

### Primary Goals
1. **Familiarity**: Match Slack's core UX patterns to minimize learning curve
2. **Decentralization**: Leverage Nostr's relay network for resilience
3. **Privacy**: End-to-end encryption for sensitive communications
4. **Interoperability**: Use standard NIPs for compatibility with ecosystem
5. **Multi-platform**: Web, Desktop (Windows/Mac/Linux), Mobile (iOS/Android)
6. **Performance**: Handle thousands of messages with smooth UX

### Success Metrics
- **Adoption**: 1,000+ active users within 6 months
- **Engagement**: Average 50+ messages per user per day
- **Retention**: 60%+ monthly active user retention
- **Performance**: <100ms message send latency, <2s load time
- **Compatibility**: Works with 80%+ of public Nostr relays

---

## 2. Market & Competitive Analysis

### Existing Nostr Clients

#### Flotilla (Closest Competitor)
**Technology**: SvelteKit + TypeScript + Welshman libraries
**Strengths**:
- Mature codebase (20k+ lines, 841 commits)
- Full NIP-29 relay-based groups implementation
- File uploads via Blossom protocol
- Threading with comments
- Cross-platform (Web/iOS/Android via Capacitor)
- Rich content support (reactions, mentions, zaps)
- Active development

**Gaps vs. Slack**:
- No user presence indicators
- No read receipts
- No typing indicators
- Limited message search
- No pinned messages
- No message scheduling
- UI feels more forum-like than chat-like

#### Other Clients

**Boris** (read.withboris.com)
- Focused on reading/bookmarking, not collaboration
- Not relevant for real-time chat

**Jumble** (jumble.imwald.eu)
- Relay discovery focus
- Basic client, not community-focused

**Satellite** (satellite.earth)
- General social client
- Limited group/community features

**Conclusion**: Flotilla is by far the closest to our vision, implementing most required infrastructure.

---

## 3. Technical Architecture Options

### Option A: Fork & Enhance Flotilla ⭐ **RECOMMENDED**

**Rationale**: Flotilla already implements 90% of required functionality.

#### Advantages
- **20k+ lines of battle-tested code**
- **All core features exist**: NIP-29 groups, file uploads, threading, reactions, cross-platform
- **Active ecosystem**: Welshman libraries actively maintained
- **Fast time-to-market**: 6-8 weeks vs. 6+ months
- **Proven architecture**: Repository pattern, derived stores, modular design
- **Mobile support**: iOS/Android via Capacitor already working

#### Required Modifications

**Easy (1-2 weeks)**
- Message pinning (new event kind)
- Enhanced search with filters
- Markdown rendering improvements
- Draft message saving
- UI polish for chat-first experience

**Medium (2-4 weeks)**
- User presence indicators
- Message scheduling
- Better emoji management
- Improved notifications
- Read receipts (optional)

**Hard (4+ weeks)**
- Full-text search indexing
- Typing indicators
- Advanced moderation tools

#### Technical Stack
```
Frontend: SvelteKit 2.46 + Svelte 5
Language: TypeScript 5.9
Nostr Client: Welshman 0.6.5
State: Svelte Stores + Repository Pattern
Styling: Tailwind CSS 3.4 + DaisyUI 4.12
Editor: TipTap 2.26
Mobile: Capacitor 7.4
Storage: IndexedDB (web) + Capacitor FS (mobile)
File Uploads: Blossom protocol + NIP-96
```

#### Estimated Timeline
- **Weeks 1-2**: Setup, architecture familiarization, planning
- **Weeks 3-4**: UI redesign for Slack-like experience
- **Weeks 5-6**: Add missing features (pinning, scheduling, presence)
- **Weeks 7-8**: Polish, testing, deployment
- **Total**: 8 weeks to production-ready MVP

#### Estimated Cost/Effort
- 1 senior full-stack developer: 8 weeks
- OR 2 mid-level developers: 8 weeks
- **Total**: ~320-640 developer hours

---

### Option B: Build from Scratch in Rust + Dioxus

**Rationale**: Maximum control, performance, and native feel.

#### Advantages
- **Performance**: Rust compiled to native/WASM is faster
- **Type safety**: Rust's strong type system
- **Memory efficiency**: Better handling of large datasets
- **Custom architecture**: No constraints from existing codebase
- **Modern Rust ecosystem**: rust-nostr SDK (supports 61+ NIPs)
- **True native apps**: Not web wrappers

#### Disadvantages
- **Time to market**: 6+ months minimum
- **Rewrite everything**: 20k+ lines from scratch
- **Smaller ecosystem**: Dioxus less mature than SvelteKit
- **Learning curve**: Rust expertise required
- **Risk**: Dioxus still evolving (not 1.0)
- **Testing burden**: Must rebuild all integrations

#### Technical Stack
```
Framework: Dioxus 0.6+ (cross-platform UI)
Language: Rust (stable)
Nostr Client: rust-nostr SDK 0.37+
State: Dioxus Signals + Context API
Styling: Tailwind via Dioxus-tailwind or CSS
Storage:
  - Web: IndexedDB via web-sys
  - Desktop: SQLite via rusqlite
  - Mobile: SQLite + native FS
File Uploads: Blossom client from rust-nostr
Platforms: Web (WASM), Desktop (native), Mobile (TBD)
```

#### Estimated Timeline
- **Weeks 1-4**: Architecture design, Dioxus prototyping
- **Weeks 5-12**: Core messaging infrastructure
- **Weeks 13-16**: File uploads, threading
- **Weeks 17-20**: Cross-platform builds
- **Weeks 21-24**: Polish, testing, deployment
- **Total**: 24 weeks (6 months) to MVP

#### Estimated Cost/Effort
- 1 senior Rust developer: 24 weeks
- OR 2 mid-level Rust developers: 24 weeks
- **Total**: ~960-1920 developer hours

---

### Recommendation: **Option A - Fork Flotilla**

**Why:**
1. **Speed to market**: 8 weeks vs. 24 weeks (3x faster)
2. **Lower risk**: Proven codebase vs. greenfield
3. **Cost effective**: ~400 hours vs. ~1200 hours (3x cheaper)
4. **Feature complete**: Most functionality already exists
5. **Cross-platform**: Already working on Web/iOS/Android
6. **Active maintenance**: Welshman libraries actively developed
7. **Incremental value**: Ship features iteratively vs. big bang

**When to choose Option B:**
- You need maximum performance (10k+ concurrent users per channel)
- You have 6+ months timeline
- You have experienced Rust team
- You need custom protocol features Welshman can't support
- You want true native UI (not web wrapper)

---

## 4. Feature Requirements

### 4.1 Core Messaging (MVP)

#### Channels (Rooms)
**Status in Flotilla**: ✅ Implemented via NIP-29

| Feature | Priority | Flotilla Status | Required Changes |
|---------|----------|-----------------|------------------|
| Create channel | P0 | ✅ Full | UI polish |
| Public channels | P0 | ✅ Full | None |
| Private channels | P0 | ✅ Full | None |
| Channel metadata (name, description, image) | P0 | ✅ Full | None |
| Channel list/sidebar | P0 | ✅ Full | UI redesign |
| Join/leave channels | P0 | ✅ Full | None |
| Channel permissions (admin/member) | P0 | ✅ Full | None |
| Invite users to channel | P0 | ✅ Full | None |
| Archive channels | P1 | ❌ Missing | New feature |
| Channel categories/folders | P2 | ❌ Missing | New feature |

#### Messages
**Status in Flotilla**: ✅ Implemented (KIND 42)

| Feature | Priority | Flotilla Status | Required Changes |
|---------|----------|-----------------|------------------|
| Send text messages | P0 | ✅ Full | None |
| Rich text formatting (bold, italic, code) | P0 | ⚠️ Partial | Add Markdown rendering |
| Emoji reactions | P0 | ✅ Full | None |
| Custom emoji | P1 | ⚠️ Partial | Add emoji management |
| Edit messages | P0 | ✅ Full | None |
| Delete messages | P0 | ✅ Full | None |
| Quote/reply to messages | P0 | ✅ Full | None |
| Mention users (@username) | P0 | ✅ Full | None |
| Mention channels (#channel) | P1 | ❌ Missing | New feature |
| Message search | P0 | ⚠️ Partial | Enhance filters |
| Pin messages | P1 | ❌ Missing | New event kind |
| Star/bookmark messages | P2 | ❌ Missing | New feature |
| Message scheduling | P2 | ❌ Missing | New feature |

#### Threading
**Status in Flotilla**: ✅ Implemented (KIND 1111 comments)

| Feature | Priority | Flotilla Status | Required Changes |
|---------|----------|-----------------|------------------|
| Reply in thread | P0 | ✅ Full | None |
| Thread view | P0 | ✅ Full | UI redesign |
| Thread notifications | P1 | ⚠️ Partial | Enhance alerts |
| Thread participants | P2 | ❌ Missing | New feature |
| Follow thread | P2 | ❌ Missing | New feature |

#### Direct Messages
**Status in Flotilla**: ✅ Implemented via NIP-17

| Feature | Priority | Flotilla Status | Required Changes |
|---------|----------|-----------------|------------------|
| 1-on-1 DMs (encrypted) | P0 | ✅ Full | None |
| Group DMs | P0 | ✅ Full | None |
| DM search | P1 | ⚠️ Partial | Enhance |
| DM notifications | P0 | ✅ Full | None |

---

### 4.2 File Sharing (MVP)

**Status in Flotilla**: ✅ Implemented via Blossom + NIP-96

| Feature | Priority | Flotilla Status | Required Changes |
|---------|----------|-----------------|------------------|
| Upload images | P0 | ✅ Full | None |
| Upload files (any type) | P0 | ✅ Full | Test more types |
| Drag-drop upload | P0 | ✅ Full | None |
| File preview (images) | P0 | ✅ Full | None |
| File compression | P0 | ✅ Full | None |
| Encrypted file uploads | P0 | ✅ Full | None |
| File size limits | P0 | ✅ Full | Configure |
| File deletion | P1 | ⚠️ Partial | Add UI |
| File search | P2 | ❌ Missing | New feature |
| File versioning | P3 | ❌ Missing | New feature |

**Technical Approach**:
- Continue using Blossom protocol (modern, decentralized)
- Fallback to NIP-96 HTTP servers if Blossom unavailable
- Client-side encryption for private channels/DMs
- Configurable file size limits per server
- Support multiple upload servers for redundancy

---

### 4.3 User Experience (MVP)

#### Authentication
**Status in Flotilla**: ✅ Implemented (NIP-07, NIP-46, NIP-01)

| Feature | Priority | Flotilla Status | Required Changes |
|---------|----------|-----------------|------------------|
| Browser extension login (NIP-07) | P0 | ✅ Full | None |
| Remote signer (NIP-46) | P0 | ✅ Full | None |
| Key management | P0 | ✅ Full | None |
| Multiple accounts | P2 | ⚠️ Partial | Add account switcher |

#### Profile
**Status in Flotilla**: ✅ Implemented (NIP-05)

| Feature | Priority | Flotilla Status | Required Changes |
|---------|----------|-----------------|------------------|
| Display name | P0 | ✅ Full | None |
| Avatar | P0 | ✅ Full | None |
| Bio | P0 | ✅ Full | None |
| NIP-05 verification | P0 | ✅ Full | None |
| Status message | P1 | ❌ Missing | New feature |
| Online presence | P1 | ❌ Missing | New event kind |

#### Notifications
**Status in Flotilla**: ✅ Implemented (Web/iOS/Android push)

| Feature | Priority | Flotilla Status | Required Changes |
|---------|----------|-----------------|------------------|
| Push notifications | P0 | ✅ Full | None |
| Desktop notifications | P0 | ✅ Full | None |
| Mobile notifications | P0 | ✅ Full | None |
| Notification preferences | P0 | ✅ Full | None |
| Mute channels | P0 | ✅ Full | None |
| Notification badges | P1 | ⚠️ Partial | Add unread counts |

#### UI/UX
| Feature | Priority | Flotilla Status | Required Changes |
|---------|----------|-----------------|------------------|
| Slack-like 3-column layout | P0 | ⚠️ Partial | Redesign |
| Dark mode | P0 | ✅ Full | None |
| Keyboard shortcuts | P1 | ❌ Missing | New feature |
| Responsive mobile | P0 | ✅ Full | Test thoroughly |
| Accessibility (a11y) | P1 | ⚠️ Partial | ARIA labels |
| Customizable themes | P2 | ⚠️ Partial | Expand options |

---

### 4.4 Advanced Features (Post-MVP)

#### Presence & Activity
| Feature | Priority | Status | Implementation |
|---------|----------|--------|----------------|
| Online/offline status | P1 | ❌ Missing | Ephemeral events |
| Typing indicators | P2 | ❌ Missing | Ephemeral events |
| Read receipts | P2 | ❌ Missing | Private events (NIP-17) |
| Last seen timestamp | P2 | ❌ Missing | Derive from messages |

#### Moderation
| Feature | Priority | Status | Implementation |
|---------|----------|--------|----------------|
| Ban users from channel | P1 | ⚠️ Partial | Enhance NIP-29 |
| Mute users | P0 | ✅ Full | None |
| Report messages | P1 | ✅ Full | None |
| Delete others' messages (admin) | P1 | ⚠️ Partial | Enhance |
| Moderation logs | P2 | ❌ Missing | New feature |

#### Search & Discovery
| Feature | Priority | Status | Implementation |
|---------|----------|--------|----------------|
| Full-text message search | P1 | ⚠️ Partial | Indexing strategy |
| User search | P1 | ✅ Full | None |
| Channel discovery | P0 | ✅ Full | None |
| Filter by date range | P2 | ❌ Missing | New feature |
| Filter by user | P2 | ❌ Missing | New feature |
| Filter by file type | P2 | ❌ Missing | New feature |

#### Integration & Automation
| Feature | Priority | Status | Implementation |
|---------|----------|--------|----------------|
| Webhooks (incoming) | P2 | ❌ Missing | New feature |
| Bots/automations | P2 | ❌ Missing | Bot framework |
| Lightning tips (zaps) | P1 | ✅ Full | None |
| Custom commands | P3 | ❌ Missing | New feature |

---

## 5. Technical Specifications

### 5.1 Nostr Protocol Details

#### Event Kinds (NIPs Used)

**Core Protocol**
- **NIP-01**: Basic event structure, signing, verification
- **NIP-02**: Contact lists, follow relationships
- **NIP-05**: DNS-based verification (username@domain.com)
- **NIP-19**: Bech32 encoding (npub, nsec, note, nevent)
- **NIP-42**: Client authentication to relays

**Messaging**
- **NIP-17**: Direct messages (encrypted, sealed, gift-wrapped)
- **NIP-28**: Public chat channels (alternative to NIP-29)
- **NIP-29**: Relay-based groups ⭐ **PRIMARY** for channels
  - KIND 39000: Room metadata
  - KIND 39001: Room members list
  - KIND 39002: Room admins list
  - KIND 39003-39008: Room management events
  - KIND 42: Room messages
  - KIND 1111: Comments/replies

**Content**
- **NIP-10**: Reply threading (e tags, p tags)
- **NIP-23**: Long-form articles
- **NIP-25**: Reactions (emoji, +1, -1)
- **NIP-30**: Custom emoji
- **NIP-94**: File metadata
- **NIP-96**: HTTP file storage
- **Blossom**: Modern file storage (preferred over NIP-96)

**User Experience**
- **NIP-07**: window.nostr browser extension API
- **NIP-46**: Nostr Connect (remote signing, Bunker)
- **NIP-44**: Encryption (ChaCha20-Poly1305)
- **NIP-51**: Lists (follows, relays, channels, mutes)
- **NIP-56**: Reporting
- **NIP-57**: Lightning Zaps (tips/payments)

**Advanced**
- **NIP-65**: Relay hints
- **NIP-72**: Moderated communities (Reddit-style)
- **NIP-98**: HTTP authentication
- **Negentropy**: Efficient event syncing

#### Custom Event Kinds (To Define)

**Presence**
```
KIND: 30078 (Ephemeral User Presence)
Tags:
  - ["d", "presence"]
  - ["status", "online" | "away" | "busy" | "offline"]
  - ["timestamp", "<unix_timestamp>"]
Content: Status message (optional)
TTL: 5 minutes
```

**Typing Indicators**
```
KIND: 30079 (Ephemeral Typing)
Tags:
  - ["h", "<room_id>"]
  - ["e", "<thread_id>"] (optional)
Content: ""
TTL: 10 seconds
```

**Pinned Messages**
```
KIND: 39009 (Room Pinned Messages)
Tags:
  - ["h", "<room_id>"]
  - ["e", "<pinned_event_id>"]
  - ["e", "<pinned_event_id>"]
  - ["reason", "<pin_reason>"] (optional)
Content: ""
Replaceable: Yes (per room)
```

**Read Receipts**
```
KIND: 15 (Encrypted Read Receipt) - reuse DM file kind
Tags:
  - ["e", "<message_event_id>"]
  - ["p", "<author_pubkey>"]
Content: Encrypted timestamp
Private: Yes (NIP-17 sealed)
```

---

### 5.2 Architecture Patterns

#### Data Flow (Fork Flotilla Approach)

```
┌─────────────────────────────────────────────┐
│              User Actions                    │
│  (send message, react, upload file)         │
└─────────────────┬───────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────┐
│           Commands Layer                     │
│  (app/core/commands.ts)                     │
│  - Validation                                │
│  - Event creation (makeMessage, makeReaction)│
│  - Signing (via Signer)                      │
│  - Thunk creation (async operations)         │
└─────────────────┬───────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────┐
│        Relay Network Layer                   │
│  (Welshman/net)                              │
│  - Connection pool                           │
│  - Load balancing                            │
│  - Fallback strategies                       │
│  - Negentropy sync                           │
└─────────────────┬───────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────┐
│         Event Repository                     │
│  (Central event store)                       │
│  - All events flow through here              │
│  - Deduplication                             │
│  - Persistence (IndexedDB/SQLite)            │
│  - Event validation                          │
└─────────────────┬───────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────┐
│        Derived Stores                        │
│  (app/core/state.ts)                        │
│  - Reactive queries on repository            │
│  - Filtered views (rooms, chats, messages)   │
│  - Computed state (membership, permissions)  │
└─────────────────┬───────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────┐
│         UI Components                        │
│  (Svelte components)                         │
│  - Subscribe to derived stores               │
│  - Auto-update on changes                    │
│  - Dispatch actions to Commands              │
└─────────────────────────────────────────────┘
```

#### State Management Pattern

**Repository Pattern**
```typescript
// Central event store
const repository = new Repository()

// Derived reactive queries
const messages = deriveEvents(repository, {
  filters: [{kinds: [MESSAGE], "#h": [roomId]}],
  includeDeleted: false
})

// Components auto-update when messages change
$: messageList = $messages
```

**Thunk Pattern for Async Operations**
```typescript
// Create and track async operations
const thunk = publishMessage({
  content: "Hello",
  roomId: "abc123"
})

// UI can show pending state
$: pendingMessages = $thunks.filter(t => t.status === "pending")
```

**Derived Stores for Computed State**
```typescript
// Reactive membership check
const isMember = derived(
  [repository, pubkey, roomId],
  ([$repo, $pk, $rid]) => {
    // Auto-recomputes when events change
    return checkMembership($repo, $pk, $rid)
  }
)
```

---

### 5.3 Cross-Platform Strategy

#### Web Platform
**Technology**: SvelteKit SSG/SPA
**Deployment**: Static hosting (Vercel, Netlify, IPFS)
**Storage**: IndexedDB
**Offline**: Service Worker + PWA manifest

#### Desktop Platform
**Technology**: Capacitor (web wrapper) OR Tauri (Rust native)
**Packaging**:
  - Windows: NSIS installer
  - macOS: DMG + App Store
  - Linux: AppImage, Snap, Flatpak
**Storage**: SQLite via Capacitor FS or Tauri API

#### Mobile Platform
**Technology**: Capacitor
**Packaging**:
  - iOS: Xcode → App Store
  - Android: Android Studio → Play Store + APK
**Storage**: Capacitor Preferences + Filesystem API
**Limitations**:
  - iOS: No NIP-57 Zaps (App Store policy)
  - Background: Limited background processing

---

### 5.4 Storage Strategy

#### Event Storage

**Web (IndexedDB)**
```javascript
Database: flotilla_events
Stores:
  - events: {id, pubkey, created_at, kind, tags, content, sig}
  - metadata: {pubkey, name, picture, about, nip05}
  - contacts: {pubkey, follows[]}
  - relays: {url, read, write}
Indexes:
  - events.kind
  - events.pubkey
  - events.created_at
  - events.tags (multi-entry)
```

**Mobile/Desktop (SQLite)**
```sql
CREATE TABLE events (
  id TEXT PRIMARY KEY,
  pubkey TEXT NOT NULL,
  created_at INTEGER NOT NULL,
  kind INTEGER NOT NULL,
  tags TEXT NOT NULL, -- JSON array
  content TEXT NOT NULL,
  sig TEXT NOT NULL
);

CREATE INDEX idx_kind ON events(kind);
CREATE INDEX idx_pubkey ON events(pubkey);
CREATE INDEX idx_created_at ON events(created_at);
CREATE INDEX idx_kind_created ON events(kind, created_at);

-- Tag searching
CREATE VIRTUAL TABLE event_tags USING fts5(
  event_id,
  tag_type,
  tag_value
);
```

#### Cache Strategy
- **Metadata**: Cache user profiles for 24 hours
- **Messages**: Keep last 1000 per channel in memory
- **Files**: Cache thumbnails locally, full files on demand
- **Relay hints**: Cache relay recommendations per pubkey
- **Search index**: Build incrementally in background

#### Pruning Strategy
- **Age-based**: Archive messages older than 90 days (configurable)
- **Size-based**: Keep max 100MB of events (configurable)
- **User-initiated**: Manual "clear cache" option
- **Smart pruning**: Keep pinned messages, recent DMs

---

### 5.5 Relay Strategy

#### Relay Selection
**Default Relay Set** (Configurable)
```
wss://relay.damus.io          # General purpose
wss://relay.nostr.band        # Indexing
wss://nos.lol                 # General purpose
wss://relay.snort.social      # General purpose
wss://relay.current.fyi       # General purpose
wss://relay.flotilla.app      # Dedicated (if running own)
```

**Space-Specific Relays**
- Each "space" can define its own relay set
- Users connect to space relays when viewing that space
- Allows communities to control their infrastructure

**Relay Hints (NIP-65)**
- Use user's relay hints for DMs
- Publish own relay hints for discoverability
- Fallback to well-known relays if hints missing

#### Relay Policies
**Connection Management**
- Max 10 concurrent relay connections
- Auto-reconnect with exponential backoff
- Health monitoring (latency, uptime)
- Fallback relays if primary unavailable

**Event Publishing**
- Publish to all writable relays in current space
- Retry failed publishes up to 3 times
- Queue events during offline periods
- Warn user if publish fails to all relays

**Event Fetching**
- Query all readable relays in parallel
- Deduplicate events by ID
- Timeout individual relays after 5 seconds
- Use Negentropy for efficient sync

---

### 5.6 Security & Privacy

#### Encryption
**Direct Messages**: NIP-17 (sealed, encrypted, gift-wrapped)
- ChaCha20-Poly1305 encryption
- Forward secrecy via one-time keys
- Metadata protection (sealed)
- Relay can't see sender/recipient

**Private Channels**: NIP-29 with private flag
- Relay controls membership (whitelist)
- Encrypted channel metadata (optional)
- Encrypted file uploads

**Key Management**
- Support hardware signers (Ledger, Trezor via NIP-46)
- Never expose nsec in plaintext
- Use Bunker for remote signing
- Support multiple signing methods

#### Privacy Protections
**Minimize Metadata Leakage**
- Use sealed DMs (NIP-17)
- Don't broadcast read receipts by default
- Optional typing indicators
- Don't expose presence to non-contacts

**Data Minimization**
- Only fetch events for joined channels
- Don't sync entire relay (use filters)
- Limit metadata caching
- Support Tor/VPN for relay connections

#### Moderation Tools
**User-Level**
- Mute users (client-side filter)
- Report users (NIP-56)
- Block DMs from non-follows

**Channel-Level (Admin)**
- Ban users from channel (NIP-29)
- Delete messages (admin only)
- Restrict posting permissions
- Require approval to join

---

## 6. Implementation Roadmap

### Phase 1: Foundation (Weeks 1-2)

**Goal**: Fork Flotilla, setup development environment, plan modifications

**Tasks**:
- [ ] Fork Flotilla repository
- [ ] Set up local development environment
- [ ] Run on web, test iOS/Android builds
- [ ] Document current architecture
- [ ] Create feature comparison matrix (current vs. target)
- [ ] Design new UI mockups for Slack-like experience
- [ ] Set up project management (GitHub Projects/Linear)
- [ ] Define custom event kinds (presence, pins, etc.)
- [ ] Write technical design doc for new features

**Deliverables**:
- Forked repository with clean commit history
- Development environment documented
- UI mockups approved
- Technical design doc

---

### Phase 2: UI Redesign (Weeks 3-4)

**Goal**: Transform Flotilla's UI to feel like Slack

**Tasks**:

**Sidebar Redesign**
- [ ] Workspace switcher (top left)
- [ ] Channel list with categories
- [ ] Unread indicators (badges)
- [ ] Direct messages section
- [ ] Add channel button (prominent)
- [ ] User profile section (bottom)

**Main Content Area**
- [ ] Channel header (name, description, member count)
- [ ] Message list with timestamps
- [ ] Message grouping (same user < 5min apart)
- [ ] Hover actions (react, reply, more)
- [ ] Thread indicator (reply count)
- [ ] Composer at bottom (always visible)

**Right Sidebar (Threads)**
- [ ] Thread view when clicking replies
- [ ] Thread participant list
- [ ] Thread header (back to channel)
- [ ] Nested replies

**Components to Create**
- [ ] `WorkspaceSwitcher.svelte`
- [ ] `ChannelSidebar.svelte`
- [ ] `ChannelHeader.svelte`
- [ ] `MessageList.svelte`
- [ ] `Message.svelte` (redesigned)
- [ ] `MessageComposer.svelte` (redesigned)
- [ ] `ThreadView.svelte`

**Deliverables**:
- New UI components implemented
- Slack-like visual design
- Responsive mobile layout
- Dark mode support maintained

---

### Phase 3: Core Features (Weeks 5-6)

**Goal**: Add missing Slack-like features

#### Week 5: Pinned Messages & Search

**Pinned Messages**
- [ ] Define KIND 39009 (pinned messages event)
- [ ] Add PIN button to message hover actions
- [ ] Create `PinnedMessagesBanner.svelte`
- [ ] Show pinned messages at top of channel
- [ ] Admin-only pinning (check permissions)
- [ ] Unpin functionality

**Enhanced Search**
- [ ] Add search bar to top navigation
- [ ] Search UI modal/overlay
- [ ] Filter by:
  - [ ] Channel
  - [ ] User
  - [ ] Date range
  - [ ] Has files
- [ ] Search results view
- [ ] Click result to jump to message

#### Week 6: Presence & Scheduling

**User Presence**
- [ ] Define KIND 30078 (presence events)
- [ ] Add presence store to state management
- [ ] Publish presence heartbeat (every 2 min)
- [ ] Subscribe to contact presence
- [ ] Show online indicator (green dot) on avatars
- [ ] Status options: Online, Away, Busy, Offline
- [ ] Optional status message

**Message Scheduling**
- [ ] Add "Schedule send" option to composer
- [ ] Date/time picker UI
- [ ] Store scheduled messages locally
- [ ] Background job to send at scheduled time
- [ ] Show scheduled messages in channel (with indicator)
- [ ] Cancel scheduled message

**Deliverables**:
- Pinned messages working
- Enhanced search functional
- Presence indicators visible
- Message scheduling working

---

### Phase 4: Polish & Advanced Features (Weeks 7-8)

#### Week 7: UX Polish

**Keyboard Shortcuts**
- [ ] ⌘/Ctrl + K: Quick switcher
- [ ] ⌘/Ctrl + F: Search
- [ ] ⌘/Ctrl + /: Keyboard shortcuts help
- [ ] ↑/↓: Navigate messages
- [ ] Esc: Close modals
- [ ] @: Mention autocomplete
- [ ] #: Channel autocomplete
- [ ] :: Emoji picker

**Notifications**
- [ ] Unread message counts per channel
- [ ] Mention badges (highlight @you mentions)
- [ ] Desktop notification improvements
- [ ] Notification sound options
- [ ] Notification preferences per channel

**Composer Enhancements**
- [ ] Draft message saving (auto-save every 5s)
- [ ] Restore draft on return to channel
- [ ] Markdown preview toggle
- [ ] File upload progress indicator
- [ ] @ mention autocomplete
- [ ] # channel autocomplete
- [ ] Emoji autocomplete

#### Week 8: Testing & Deployment

**Testing**
- [ ] Manual testing checklist
- [ ] Cross-browser testing (Chrome, Firefox, Safari)
- [ ] Mobile testing (iOS, Android)
- [ ] Desktop builds testing (Windows, Mac, Linux)
- [ ] Performance testing (1000+ messages)
- [ ] Accessibility audit
- [ ] Security audit (key management, encryption)

**Deployment**
- [ ] Set up production relays
- [ ] Configure Blossom file servers
- [ ] Set up monitoring (Sentry)
- [ ] Create documentation
- [ ] Write user guides
- [ ] Deploy web version
- [ ] Submit iOS app (if desired)
- [ ] Submit Android app (if desired)
- [ ] Create landing page
- [ ] Announce launch

**Deliverables**:
- Production-ready application
- Deployed to web
- Mobile apps submitted
- Documentation complete
- Launch announcement

---

### Phase 5: Post-Launch (Weeks 9+)

**Ongoing Development**

**Week 9-10: Community Feedback**
- [ ] Monitor user feedback
- [ ] Fix critical bugs
- [ ] Performance optimizations
- [ ] UX improvements based on feedback

**Week 11-12: Advanced Features**
- [ ] Read receipts (opt-in)
- [ ] Typing indicators (opt-in)
- [ ] Full-text search indexing
- [ ] Message history export
- [ ] Channel templates
- [ ] Custom emoji upload

**Week 13+: Ecosystem Integration**
- [ ] Bot framework/API
- [ ] Webhook support
- [ ] Zap split payments (channel tips)
- [ ] Integration marketplace
- [ ] Plugin system

---

## 7. Success Metrics & KPIs

### Product Metrics

**Adoption**
- **Target**: 1,000 registered users in 6 months
- **Measure**: Unique pubkeys that have sent 1+ message

**Engagement**
- **Target**: 50+ messages per active user per day
- **Measure**: Total messages / active users

**Retention**
- **Target**: 60% monthly active user retention
- **Measure**: Users active in month N who are active in month N+1

**Channel Activity**
- **Target**: 20+ channels with 10+ active members
- **Measure**: Channels with 10+ unique senders in past 30 days

### Technical Metrics

**Performance**
- **Message send latency**: <100ms (p95)
- **App load time**: <2s (p95)
- **Memory usage**: <200MB (web), <300MB (mobile)
- **Offline support**: Queue 100+ messages

**Reliability**
- **Relay uptime**: >99% (if running own)
- **Message delivery**: >99.5% (within 5s)
- **File upload success**: >98%

**Compatibility**
- **Relay compatibility**: Works with 80%+ of public relays
- **Client interop**: Messages visible in other NIP-29 clients (e.g., Chachi)
- **Platform support**: Web + iOS + Android + Desktop (3+ platforms)

### Business Metrics (if applicable)

**Cost Efficiency**
- **Infrastructure cost**: <$500/month for 1000 users
- **File storage cost**: <$100/month for 1000 users

**Community Growth**
- **GitHub stars**: 500+ in 6 months
- **Contributors**: 10+ contributors
- **Forks**: 50+ forks

---

## 8. Risks & Mitigations

### Technical Risks

#### Risk: Welshman Library Breaking Changes
**Probability**: Medium
**Impact**: High
**Mitigation**:
- Fork Welshman libraries at known-good version
- Monitor upstream changes closely
- Test updates in staging before production
- Maintain minimal patches if fork diverges

#### Risk: Relay Network Instability
**Probability**: Medium
**Impact**: Medium
**Mitigation**:
- Support multiple relays per space
- Auto-failover to backup relays
- Run own reliable relay for critical channels
- Implement Negentropy for efficient re-sync

#### Risk: Mobile App Store Rejection
**Probability**: Low (iOS), Very Low (Android)
**Impact**: Medium
**Mitigation**:
- Study App Store guidelines carefully
- Disable controversial features on iOS (e.g., Zaps)
- Provide clear moderation tools
- Be prepared to publish as PWA if rejected

#### Risk: Performance Issues with Large Channels
**Probability**: Medium
**Impact**: High
**Mitigation**:
- Implement message pagination (load on scroll)
- Limit initial load to 100 most recent
- Virtual scrolling for long lists
- Background indexing for search
- Optimize rendering (Svelte is already fast)

### Product Risks

#### Risk: Users Don't Understand Nostr Concepts
**Probability**: High
**Impact**: High
**Mitigation**:
- Abstract Nostr complexity (hide relays, keys)
- Provide clear onboarding flow
- Use familiar Slack terminology
- Add in-app help and tutorials
- Provide demo instance with test channels

#### Risk: Low Adoption (Chicken-Egg Problem)
**Probability**: Medium
**Impact**: High
**Mitigation**:
- Seed with active communities (Bitcoin, Nostr dev)
- Create demo channels with bots for activity
- Partner with DAOs/communities to migrate
- Provide incentives (Zaps) for early adopters
- Cross-promote in Nostr ecosystem

#### Risk: Competing Clients Improve Faster
**Probability**: Medium
**Impact**: Medium
**Mitigation**:
- Move fast (8 week timeline)
- Focus on UX differentiation (Slack-like feel)
- Open source to attract contributors
- Build ecosystem (plugins, bots)
- Regular feature releases (2-week sprints)

### Security Risks

#### Risk: Private Key Compromise
**Probability**: Low
**Impact**: Critical
**Mitigation**:
- Never store nsec in plaintext
- Support hardware signers
- Recommend Bunker (NIP-46) for high-value accounts
- Clear security warnings in UI
- Provide key rotation guidance

#### Risk: Relay Operator Reading Private Messages
**Probability**: Low (with NIP-17)
**Impact**: High
**Mitigation**:
- Use NIP-17 sealed DMs (relay can't see metadata)
- Educate users on encryption
- Warn when channel is not encrypted
- Support Tor for anonymous relay access

---

## 9. Open Questions & Decisions Needed

### Technical Decisions

**Q1: Should we support NIP-28 (public chat) in addition to NIP-29?**
- **Option A**: NIP-29 only (simpler, better moderation)
- **Option B**: Both (more flexible, higher compatibility)
- **Recommendation**: NIP-29 only for MVP, evaluate demand for NIP-28

**Q2: Should presence be opt-in or opt-out?**
- **Option A**: Opt-in (privacy-first, less relay traffic)
- **Option B**: Opt-out (better UX, Slack-like)
- **Recommendation**: Opt-out with clear toggle in settings

**Q3: How to handle message history for new channel members?**
- **Option A**: Show all history (like Slack)
- **Option B**: Show only from join time (more private)
- **Recommendation**: Admin-configurable per channel

**Q4: Should we run our own relay or rely on public relays?**
- **Option A**: Run own relay (better reliability, control)
- **Option B**: Public relays only (decentralized, no infra cost)
- **Recommendation**: Both - default to public, offer dedicated for teams

**Q5: Mobile strategy - Capacitor or React Native?**
- **Option A**: Keep Capacitor (web wrapper, simpler)
- **Option B**: Switch to React Native (better performance)
- **Recommendation**: Keep Capacitor for MVP (Flotilla already uses it)

### Product Decisions

**Q6: Freemium model or fully open source?**
- **Option A**: Freemium (free public, paid private channels)
- **Option B**: Fully open source (donations, hosting services)
- **Recommendation**: Fully open source, offer paid hosted relays for teams

**Q7: Target audience priority?**
- **Option A**: Crypto/Bitcoin communities first
- **Option B**: General remote teams
- **Recommendation**: Crypto first (understand Nostr), expand later

**Q8: Branding - fork Flotilla or rebrand completely?**
- **Option A**: Fork with credit (Flotilla Pro, Flotilla Teams)
- **Option B**: Rebrand completely (new name, new identity)
- **Recommendation**: Rebrand to differentiate UX vision

### Naming Ideas (if rebranding)
- **Relay** (simple, obvious)
- **Conductor** (orchestrates conversations)
- **Nexus** (connection point)
- **Beacon** (community gathering point)
- **Outpost** (decentralized communication post)
- **Campfire** (gathering place)
- **Groundwire** (communication channel)

---

## 10. Conclusion

This PRD outlines a comprehensive approach to building a **Nostr-based Slack alternative** optimized for fluid communities. The recommended approach is to **fork and enhance Flotilla**, which already implements 90% of required functionality, reducing development time from 6 months to 8 weeks.

### Key Takeaways

1. **Flotilla is production-ready foundation**
   - Mature codebase with all core features
   - Cross-platform support (Web/iOS/Android)
   - Battle-tested architecture

2. **Missing features are additive, not architectural**
   - Pinned messages, presence, search enhancements
   - All can be added without major refactoring
   - Estimated 6-8 weeks to Slack-parity

3. **Nostr provides unique advantages**
   - Censorship resistance
   - User sovereignty (own your identity)
   - Interoperability (works with other clients)
   - Privacy (end-to-end encryption)
   - No platform risk

4. **Path to market is clear**
   - Fork Flotilla (Week 1-2)
   - Redesign UI (Week 3-4)
   - Add features (Week 5-6)
   - Polish & ship (Week 7-8)

### Next Steps

1. **Decide on approach**: Approve fork strategy vs. Rust/Dioxus rewrite
2. **Secure resources**: 1-2 developers for 8 weeks
3. **Fork repository**: Create clean fork of Flotilla
4. **Create mockups**: Design Slack-like UI in Figma
5. **Start development**: Follow roadmap in this PRD

### Success Vision (6 Months Post-Launch)

- **1,000+ active users** across 50+ communities
- **50+ messages per user per day** (high engagement)
- **20+ thriving channels** with active discussions
- **99%+ message delivery** (reliable infrastructure)
- **4.5+ star rating** (excellent UX)
- **Active contributor community** (10+ external contributors)
- **Reference implementation** for NIP-29 Slack-like clients

This project has the potential to become the **de facto collaboration platform for decentralized communities**, combining the familiarity of Slack with the sovereignty of Nostr.

---

## Appendix

### A. Flotilla Analysis Summary

See comprehensive Flotilla codebase analysis in this document's research section.

**Key Stats**:
- 20,020 lines of TypeScript/Svelte
- 273 source files
- 175+ reusable components
- 841 commits since August 2024
- Active development

**Implemented NIPs**: 1, 2, 5, 7, 10, 17, 19, 29, 42, 44, 46, 51, 56, 57, 94, 96, 98, Blossom, Negentropy

**What Works**: Channels, DMs, threading, reactions, file uploads, cross-platform, notifications

**What Needs Work**: UX polish, search, presence, pinning, scheduling

### B. Competitor Analysis

**Slack** (Centralized)
- Excellent UX (gold standard)
- Proprietary, vendor lock-in
- Expensive ($8-15/user/month)
- Subject to censorship

**Discord** (Centralized)
- Gaming-focused
- Voice/video emphasis
- Freemium model
- Owned by single company

**Matrix/Element** (Decentralized)
- Federated protocol
- E2E encryption
- Complex UX
- Performance issues at scale

**Flotilla** (Nostr)
- Decentralized, Nostr-based
- Good foundation
- Forum-like UX (not Slack-like)
- Limited polish

**Our Advantage**: Slack UX + Nostr decentralization + Open source

### C. Technical References

**Nostr Resources**:
- NIPs: https://github.com/nostr-protocol/nips
- rust-nostr: https://github.com/rust-nostr/nostr
- Welshman: https://github.com/coracle-social/welshman
- Flotilla: https://github.com/coracle-social/flotilla

**Framework Resources**:
- SvelteKit: https://kit.svelte.dev/
- Dioxus: https://dioxuslabs.com/
- Capacitor: https://capacitorjs.com/
- Tauri: https://tauri.app/

**File Storage**:
- Blossom: https://github.com/hzrd149/blossom
- NIP-96: https://github.com/nostr-protocol/nips/blob/master/96.md

### D. Glossary

- **Nostr**: Notes and Other Stuff Transmitted by Relays
- **NIP**: Nostr Implementation Possibility (protocol spec)
- **Relay**: Server that stores and forwards Nostr events
- **Event**: Signed JSON object (message, reaction, etc.)
- **KIND**: Event type identifier (e.g., KIND 1 = note)
- **Pubkey**: Public key (user identity)
- **Nsec**: Private key (secret, signs events)
- **NIP-29**: Relay-based groups specification
- **Welshman**: Comprehensive Nostr client library suite
- **Blossom**: Modern decentralized file storage protocol
- **Zap**: Lightning Network tip/payment on Nostr
- **Bunker**: Remote signing service (NIP-46)

---

**Document Version**: 1.0
**Last Updated**: 2025-11-11
**Author**: Claude (Anthropic)
**Status**: Draft for Review

# Nostr Slack Client - Ideas & Research

## Core Vision

Build a **Slack-like collaboration platform** on Nostr that enables fluid communities to communicate through channels, share files, create threads, and collaborate in a decentralized, censorship-resistant environment.

**Key Principles**:
- Familiar UX (Slack-like)
- Decentralized infrastructure (Nostr)
- User sovereignty (own your data/identity)
- Cross-platform (Web, Desktop, Mobile)
- Privacy-first (E2E encryption)

---

## Research Findings

### Existing Nostr Clients Analysis

#### 1. Flotilla ⭐ **CLOSEST TO VISION**

**Repository**: https://github.com/coracle-social/flotilla

**What It Does**:
- Relay-based communities (relays = groups)
- Full NIP-29 implementation (closed groups with permissions)
- File uploads via Blossom protocol
- Threading with comments
- Direct messages (NIP-17 encrypted)
- Cross-platform: Web/iOS/Android via Capacitor
- Rich content support (reactions, mentions, zaps, emojis)

**Technology**:
- SvelteKit + TypeScript
- Welshman library suite (comprehensive Nostr client libs)
- 20,020 lines of code, 175+ components
- Active development (841 commits)

**Strengths**:
- Most feature-complete for communities
- Well-architected (repository pattern, derived stores)
- Already solves hard problems (relay selection, encryption, mobile)
- Production-ready foundation

**Gaps vs. Slack**:
- UI feels forum-like, not chat-like
- No user presence indicators
- No read receipts
- No typing indicators
- Limited search functionality
- No pinned messages
- No message scheduling

**Modification Feasibility**: ✅ High
- 90% of features already exist
- Missing features are additive (no architecture changes)
- Estimated 6-8 weeks to Slack-parity

---

#### 2. Boris

**Repository**: https://github.com/dergigi/boris
**URL**: read.withboris.com

**What It Does**:
- "Read it later" service for Nostr
- Article bookmarking and highlighting
- Social highlighting (see what your network highlights)

**Technology**: TypeScript, web-based

**Relevance**: ❌ Low
- Not a communication/collaboration tool
- Reading-focused, not real-time chat
- Interesting UI patterns for content curation

---

#### 3. Jumble

**Repository**: https://github.com/nostr-net/jumble
**Branch**: imwald

**What It Does**:
- Relay feed browsing
- Relay discovery
- General Nostr client

**Technology**: TypeScript, React, Vite

**Relevance**: ❌ Low
- Relay discovery focus
- Basic client, not community-focused
- No advanced group/channel features

---

#### 4. Satellite

**Repository**: https://github.com/lovvtide/satellite-web
**URL**: satellite.earth

**What It Does**:
- General social Nostr client
- Web-based

**Technology**: JavaScript 99.7%, Vite

**Relevance**: ⚠️ Medium
- Has community features
- Source code not fully visible in README
- Would need deeper analysis

**Note**: Limited documentation, actual capabilities unclear from repo overview

---

### Technology Stack Analysis

#### Option A: Fork Flotilla (SvelteKit + TypeScript) ⭐ **RECOMMENDED**

**Pros**:
- 20k+ lines of working code
- All core features implemented
- Cross-platform via Capacitor
- Active ecosystem (Welshman)
- 8 week timeline

**Cons**:
- Not Rust (if that's a preference)
- Web wrapper for mobile (not true native)
- Inherits any Welshman limitations

**Best For**: Fast time-to-market, proven architecture, lower risk

---

#### Option B: Build in Rust + Dioxus

**Pros**:
- Maximum performance (native/WASM)
- Strong type safety (Rust)
- True native apps
- rust-nostr SDK (61+ NIPs supported)
- Full control over architecture

**Cons**:
- 6+ month timeline (3x longer)
- Rewrite everything from scratch
- Dioxus less mature than SvelteKit
- Smaller ecosystem
- Higher risk

**Best For**: Long-term investment, performance critical, Rust expertise available

---

### Nostr Protocol Research

#### Key NIPs for Collaboration Platform

**Foundation** (Must-Have):
- **NIP-01**: Basic protocol, event signing
- **NIP-29**: Relay-based groups ⭐ **CORE** for channels
- **NIP-17**: Private encrypted messages (DMs)
- **NIP-10**: Reply threading

**Rich Content** (Must-Have):
- **NIP-25**: Reactions (emoji, +1, -1)
- **NIP-30**: Custom emoji
- **NIP-94**: File metadata
- **NIP-96**: HTTP file storage
- **Blossom**: Modern file storage (preferred)

**User Experience** (Important):
- **NIP-07**: Browser extension signing
- **NIP-46**: Remote signing (Bunker)
- **NIP-42**: Relay authentication
- **NIP-44**: Encryption (ChaCha20)
- **NIP-51**: Lists (channels, mutes, follows)
- **NIP-57**: Lightning Zaps (tips)

**Advanced** (Optional):
- **NIP-28**: Public chat (alternative to NIP-29)
- **NIP-56**: Reporting
- **NIP-72**: Moderated communities (Reddit-style)
- **Negentropy**: Efficient event syncing

#### Custom NIPs to Define

**1. User Presence** (Not standardized yet)
```
KIND: 30078 (Ephemeral User Presence)
Tags:
  - ["d", "presence"]
  - ["status", "online"|"away"|"busy"|"offline"]
  - ["timestamp", <unix_timestamp>]
Content: Optional status message
TTL: 5 minutes
```

**2. Typing Indicators** (Not standardized yet)
```
KIND: 30079 (Ephemeral Typing)
Tags:
  - ["h", <room_id>]
  - ["e", <thread_id>] (optional)
Content: ""
TTL: 10 seconds
```

**3. Pinned Messages**
```
KIND: 39009 (Room Pinned Messages)
Tags:
  - ["h", <room_id>]
  - ["e", <pinned_message_id>]
  - ["reason", <optional_reason>]
Content: ""
Replaceable: Yes (per room)
```

**4. Read Receipts** (Privacy-sensitive)
```
KIND: 15 (Encrypted Read Receipt)
Tags:
  - ["e", <message_id>]
  - ["p", <author_pubkey>]
Content: Encrypted timestamp
Private: Yes (NIP-17 sealed)
```

---

### Slack Architecture Patterns

**Key Learnings**:

1. **3-Column Layout**
   - Left: Workspace/channels sidebar
   - Center: Message list + composer
   - Right: Thread/details sidebar (collapsible)

2. **Workspace Model**
   - Logical boundary for channels, users, settings
   - Maps to Nostr "Space" (relay-based community)

3. **Channel Organization**
   - Public channels (anyone can join)
   - Private channels (invite-only)
   - Channel categories/folders
   - Prefixes for organization (#team-, #project-)
   - 2-3x more channels than members

4. **Threading**
   - Reply in channel vs. reply in thread
   - Thread view shows all replies
   - Thread participant list
   - Unread indicators per thread

5. **Message Features**
   - Edit/delete messages
   - Reactions (emoji)
   - Message pinning
   - Message starring/bookmarking
   - Rich formatting (bold, italic, code)
   - File attachments inline

6. **Search**
   - Full-text search
   - Filter by: channel, user, date, has:files
   - Search suggestions
   - Recent searches

7. **Presence**
   - Online/offline/away status
   - "User is typing..." indicators
   - Last seen timestamps
   - Active/inactive states

8. **Notifications**
   - @mentions highlight
   - Unread badges per channel
   - Desktop/mobile push notifications
   - Customizable per channel
   - Mute channels

---

## Architectural Decisions

### Channel Model: NIP-29 (Relay-Based Groups) ✅

**Decision**: Use NIP-29 for channels, not NIP-28

**Rationale**:
- Better access control (closed membership)
- Admin permissions for moderation
- Room metadata (name, description, picture)
- Join requests and invitations
- More Slack-like than NIP-28 public chat

**Implementation**:
```
Channel = Relay URL + 'h' tag (group ID)

Example:
Relay: wss://relay.mycompany.com
Room: 'h' = "engineering"
→ Full ID: "relay.mycompany.com'engineering"

Membership:
- Public: Anyone can join via ROOM_JOIN event
- Private: Invite-only via ROOM_ADD_MEMBER event
- Restricted: Join requires admin approval
- Hidden: Unlisted, must know exact 'h' tag
```

---

### File Storage: Blossom + NIP-96 ✅

**Decision**: Use Blossom as primary, NIP-96 as fallback

**Rationale**:
- Blossom is modern, actively developed
- SHA-256 content addressing (deduplication)
- NIP-94 metadata tags (file info)
- Multiple server support (redundancy)
- Client-side encryption for private content

**Implementation**:
```typescript
Upload Flow:
1. Compress image (if image)
2. Encrypt (if private channel/DM)
3. Upload to Blossom server(s)
4. Get SHA-256 hash + URL
5. Create NIP-94 metadata tags
6. Publish message with file reference

Download Flow:
1. Read .imeta tags from message
2. Verify SHA-256 hash
3. Decrypt (if encrypted)
4. Display/download
```

**Blossom Servers** (Configurable):
- User can add their own Blossom servers
- App provides default public servers
- Communities can run dedicated servers

---

### Threading: NIP-10 + KIND 1111 Comments ✅

**Decision**: Use NIP-10 reply structure + KIND 1111 for comments

**Rationale**:
- NIP-10 is standard for threaded replies
- KIND 1111 used for comments in Flotilla (works well)
- 'e' tags for parent/root references
- 'p' tags for mentions

**Implementation**:
```
Message: KIND 42 (room message)
Reply:   KIND 1111 (comment on KIND 42)

Tags:
- ["e", <root_event_id>, "", "root"]
- ["e", <parent_event_id>, "", "reply"]
- ["p", <mentioned_pubkey>]
- ["h", <room_id>]

Thread View:
- Show root message at top
- List all KIND 1111 comments below
- Nest replies if replying to comment
- Show participant avatars
```

---

### State Management: Repository Pattern ✅

**Decision**: Use Flotilla's repository pattern with derived stores

**Rationale**:
- All events flow through central repository
- Derived stores provide reactive queries
- Svelte stores handle reactivity naturally
- Clean separation of concerns

**Implementation**:
```typescript
Repository (Central Event Store)
    ↓
Derived Stores (Filtered/Computed Views)
    ↓
UI Components (Auto-update on changes)
    ↑
Commands (Create/Sign/Publish Events)
    ↑
User Actions

Example:
const messages = deriveEvents(repository, {
  filters: [{kinds: [MESSAGE], "#h": [roomId]}],
  includeDeleted: false
})

// Component auto-updates when new messages arrive
$: messageList = $messages
```

---

### Cross-Platform: Capacitor ✅

**Decision**: Use Capacitor for mobile (same as Flotilla)

**Rationale**:
- Proven to work (Flotilla ships on iOS/Android)
- Web → native with minimal changes
- Good plugin ecosystem
- Easier than React Native or native development

**Platforms**:
- **Web**: SvelteKit SPA/SSG, deploy static
- **iOS**: Capacitor → Xcode → App Store
- **Android**: Capacitor → Android Studio → Play Store
- **Desktop**: Capacitor + Electron OR Tauri (future)

**Storage**:
- Web: IndexedDB
- Mobile: Capacitor Filesystem + Preferences
- Desktop: SQLite (if Tauri) or IndexedDB (if Electron)

---

### Authentication: Multi-Method ✅

**Decision**: Support NIP-07, NIP-46, and direct nsec (discouraged)

**Rationale**:
- NIP-07: Browser extensions (Alby, nos2x) - most common
- NIP-46: Remote signers (Bunker) - most secure
- Direct nsec: Fallback for onboarding - least secure

**Implementation**:
```typescript
Login Methods:
1. "Connect with Extension" (NIP-07)
   - window.nostr.getPublicKey()
   - window.nostr.signEvent()

2. "Connect with Bunker" (NIP-46)
   - Remote signer via relay
   - QR code pairing
   - Hardware wallet support

3. "Enter nsec" (discouraged)
   - For testing/demo only
   - Show security warning
   - Encrypt and store locally
```

---

## Feature Priority Matrix

### P0 - Must Have (MVP)

**Messaging**:
- [x] Send/receive messages in channels (Flotilla: ✅)
- [x] Direct messages 1-on-1 and groups (Flotilla: ✅)
- [x] Edit/delete own messages (Flotilla: ✅)
- [x] Quote/reply to messages (Flotilla: ✅)
- [x] @-mentions (Flotilla: ✅)
- [x] Emoji reactions (Flotilla: ✅)
- [ ] Slack-like UI (3-column layout) - **NEEDED**

**Channels**:
- [x] Create public/private channels (Flotilla: ✅)
- [x] Join/leave channels (Flotilla: ✅)
- [x] Channel list sidebar (Flotilla: ✅ but needs redesign)
- [x] Channel metadata (name, description, image) (Flotilla: ✅)
- [x] Channel permissions (admin/member) (Flotilla: ✅)

**Files**:
- [x] Upload images (Flotilla: ✅)
- [x] Upload any file type (Flotilla: ✅)
- [x] Drag-drop upload (Flotilla: ✅)
- [x] Image preview (Flotilla: ✅)
- [x] Encrypted uploads for DMs (Flotilla: ✅)

**Threading**:
- [x] Reply in thread (Flotilla: ✅)
- [x] Thread view (Flotilla: ✅ but needs redesign)
- [x] Thread notifications (Flotilla: ⚠️ partial)

**Auth & Profile**:
- [x] Browser extension login (Flotilla: ✅)
- [x] Remote signer support (Flotilla: ✅)
- [x] User profiles (Flotilla: ✅)
- [x] Avatar, display name (Flotilla: ✅)

---

### P1 - Should Have (MVP)

- [ ] Enhanced search with filters - ⭐ **PRIORITY**
- [x] Rich formatting (bold/italic/code) (Flotilla: ⚠️ partial - needs enhancement)
- [ ] Keyboard shortcuts (Cmd+F, Cmd+K) - **NEW**
- [ ] Unread message counts - **NEW**
- [ ] Draft message saving - **NEW**

---

### P2 - Nice to Have (Post-Launch)

- [ ] Pinned messages - **NEW**
- [ ] User presence (online/offline) - **NEW**
- [ ] Message scheduling - **NEW**
- [ ] Channel categories/folders - **NEW**
- [ ] Star/bookmark messages - **NEW**
- [ ] Custom emoji upload - **NEW**
- [ ] Full-text search indexing (with persistence) - **NEW**
- [ ] Archive channels - **NEW**
- [ ] Notification preferences per channel - **ENHANCE**

---

### P3 - Future Ideas

- [ ] Typing indicators
- [ ] Read receipts (opt-in)
- [ ] Voice messages
- [ ] Video/audio calls (WebRTC)
- [ ] Screen sharing
- [ ] Bots/webhooks framework
- [ ] Custom themes
- [ ] Plugin system
- [ ] Integration marketplace
- [ ] Calendar integration
- [ ] Task/todo integration
- [ ] Polls
- [ ] Workflows/automation
- [ ] Analytics dashboard
- [ ] Admin panel

---

## Open Questions

### Technical

**Q1**: Should we support both NIP-28 and NIP-29, or just NIP-29?
- **Answer**: NIP-29 only for MVP. NIP-28 if user demand.

**Q2**: How to handle message history for new channel members?
- **Option A**: Show all history (Slack-like)
- **Option B**: Show only from join time (more private)
- **Recommendation**: Admin-configurable per channel

**Q3**: Should presence be opt-out or opt-in?
- **Option A**: Opt-out (better UX, more Slack-like)
- **Option B**: Opt-in (more private)
- **Recommendation**: Opt-out with prominent settings toggle

**Q4**: Run own relay or rely on public relays?
- **Answer**: Both! Default to public, offer hosted relay for teams/communities

**Q5**: Mobile strategy - keep Capacitor or switch to something else?
- **Answer**: Keep Capacitor (proven to work in Flotilla)

---

### Product

**Q6**: Freemium or fully open source?
- **Option A**: Freemium (free public, paid private)
- **Option B**: Fully open source, offer paid hosting
- **Recommendation**: Fully open source, monetize via hosted relay/support

**Q7**: Target audience?
- **Answer**: Start with crypto/Bitcoin/Nostr communities (they understand decentralization), expand to general remote teams later

**Q8**: Branding - fork Flotilla or rebrand?
- **Option A**: Fork with credit (Flotilla Pro)
- **Option B**: Rebrand completely (new name)
- **Recommendation**: Rebrand to differentiate UX vision

**Name Ideas**:
- Relay
- Conductor
- Nexus
- Beacon
- Outpost
- Campfire
- Groundwire
- Wavelength
- Signal (taken?)
- Frequency

---

## Success Metrics

### Adoption Goals (6 months)
- 1,000+ active users
- 50+ active communities/spaces
- 20+ channels with 10+ members each
- 50+ messages per user per day
- 60%+ monthly retention

### Technical Goals
- <100ms message send latency (p95)
- <2s app load time (p95)
- >99.5% message delivery rate
- Works with 80%+ of public relays
- Interoperable with other NIP-29 clients

### Community Goals
- 500+ GitHub stars
- 10+ external contributors
- 50+ forks
- Reference implementation for NIP-29 Slack-like clients

---

## Next Steps

1. **Decision**: Approve fork Flotilla strategy (vs. Rust/Dioxus rewrite)
2. **Fork**: Create clean fork of Flotilla repository
3. **Mockups**: Design Slack-like UI in Figma
4. **Setup**: Development environment and project management
5. **Start**: Follow 8-week roadmap in PRD

---

## Resources

### Repositories
- Flotilla: https://github.com/coracle-social/flotilla
- rust-nostr: https://github.com/rust-nostr/nostr
- Welshman: https://github.com/coracle-social/welshman
- NIPs: https://github.com/nostr-protocol/nips

### Documentation
- Nostr NIPs: https://nips.nostr.com/
- rust-nostr book: https://rust-nostr.org/
- SvelteKit: https://kit.svelte.dev/
- Dioxus: https://dioxuslabs.com/
- Capacitor: https://capacitorjs.com/

### Inspiration
- Slack: https://slack.com/ (UX patterns)
- Discord: https://discord.com/ (communities)
- Matrix/Element: https://element.io/ (decentralization)
- Flotilla: https://flotilla.app/ (Nostr implementation)

---

**Last Updated**: 2025-11-11
**Status**: Research Complete, Ready for Implementation

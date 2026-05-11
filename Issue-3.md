# Issue 3 Documentation: Persist collapsed state for message attachments across channel switches

## 1) Issue Description

- **Project issue tracker ID/link:** [RocketChat #40337](https://github.com/RocketChat/Rocket.Chat/issues/40337)
- **Title:** Collapsed attachment state is lost when switching channels
- **Context / most relevant findings:**
  - When a user collapses a message attachment such as an image, GIF, video, audio, or file preview, that state was only kept in React component memory.
  - Switching to another channel unmounted the message list, so the attachment rendered expanded again when the user returned.
  - This created unnecessary friction in media-heavy channels, because users had to collapse the same attachments repeatedly.
- **Pull Request:** [RocketChat #40359](https://github.com/RocketChat/Rocket.Chat/pull/40359)
The fix persists the collapsed/expanded state per attachment for the duration of the browser session, so returning to a channel keeps the user’s last interaction intact.

---

## 2) Requirements

### User story
As a **user reading a channel with media attachments**, I want a **collapsed attachment to stay collapsed when I switch channels and come back**, so I do not need to re-collapse the same content every time.

### Acceptance criteria
- When a user collapses an attachment, that state is remembered after switching to another channel and returning.
- The persistence should apply to message attachment previews that support collapsing.
- The state should be **session-scoped**, not permanent across browser restarts.
- Existing collapse behavior, UI, and interaction should remain unchanged apart from persistence.

---

## 3) Design of the fix

### Core idea
The attachment collapse state was previously derived only from React state, which disappeared when the component unmounted. The fix changes the collapse hook to read and write the state from `sessionStorage`, using a stable storage key per attachment.

### Sequence diagram

```mermaid
sequenceDiagram
	actor User
	participant UI as Message Attachment UI
	participant Hook as useCollapse
	participant Storage as sessionStorage

	User->>UI: Collapse attachment
	UI->>Hook: Toggle collapse
	Hook->>Storage: Save collapsed=true for attachment key

	User->>UI: Switch channel
	UI->>UI: Message list unmounts

	User->>UI: Return to channel
	UI->>Hook: Mount attachment
	Hook->>Storage: Read stored collapsed state
	Hook->>UI: Render attachment in previous state
```

### Architecture summary

```text
Message Attachment Components
    ↓
MessageCollapsible
    ↓
useCollapse(attachmentCollapsed, storageKey)
    ↓
sessionStorage
```

---

## 4) The fix

### Summary of what was implemented
- Replaced the purely in-memory collapse toggle with a persisted version in `useCollapse`.
- Added a `storageKey` prop so each attachment can persist its own state independently.
- Passed attachment identifiers into `MessageCollapsible` from the supported attachment components.
- Kept the UI and collapse interaction unchanged, only adding persistence behind the scenes.

### Files changed
- `apps/meteor/client/components/message/hooks/useCollapse.tsx`
- `apps/meteor/client/components/message/MessageCollapsible.tsx`
- `apps/meteor/client/components/message/content/attachments/file/ImageAttachment.tsx`
- `apps/meteor/client/components/message/content/attachments/file/VideoAttachment.tsx`
- `apps/meteor/client/components/message/content/attachments/file/AudioAttachment.tsx`
- `apps/meteor/client/components/message/content/attachments/file/GenericFileAttachment.tsx`
- `apps/meteor/client/components/message/content/attachments/DefaultAttachment.tsx`

---

## 5) Patch summary

### `useCollapse.tsx`
- Added a session storage prefix.
- Read the initial collapsed value from `sessionStorage` when available.
- Wrote the updated value back on every toggle.
- Kept a fallback to the original default collapse logic.
- Added safe `try/catch` handling for environments where `sessionStorage` may be unavailable.

### `MessageCollapsible.tsx`
- Added a `storageKey` prop.
- Passed that key into `useCollapse`.

### Attachment components
- Passed each attachment’s ID as the persistence key.
- Applied to:
  - image attachments
  - video attachments
  - audio attachments
  - generic file attachments
  - default attachments

---

## 6) Example implementation notes

### `useCollapse`

```ts
const SESSION_STORAGE_PREFIX = 'rc_attachment_collapsed_';

export const useCollapse = (
	attachmentCollapsed?: boolean,
	storageKey?: string,
): [collapsed: boolean, node: ReactNode] => {
	// Reads from sessionStorage first, then falls back to the default logic
	// Writes the updated state back on each toggle
};
```

### `MessageCollapsible`

```tsx
const [collapsed, collapse] = useCollapse(isCollapsed, storageKey);
```

### Attachment usage

```tsx
<MessageCollapsible
	title={title}
	hasDownload={hasDownload}
	link={...}
	size={size}
	isCollapsed={collapsed}
	storageKey={id}
>
```

---

## 7) Testing & verification

### Manual verification
1. Post a message with an image or GIF attachment.
2. Collapse the attachment.
3. Switch to another channel.
4. Return to the original channel.

### Results
- The attachment remains collapsed after returning.
- The state is preserved only for the current browser session.

### Additional checks
- Collapsing and expanding still works normally.
- Attachments without a usable storage key still fall back to the default behavior.
- No visible UI changes were introduced.

## 8) Demo Video (post-fixes)

### Video showcasing the persistent attachment collapse state


https://github.com/user-attachments/assets/fcf8ce47-96c8-41b7-a678-ec4c9c428003


---
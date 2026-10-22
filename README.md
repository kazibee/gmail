# @kazibee/gmail

Gmail tool for kazibee. Supports message read/send/reply, labels, drafts, filters, and attachments (local + Google Drive).

## Install

In the Kazibee desktop app, open **Settings → Tools → Add Extension → Install** and enter
`github:kazibee/gmail`. The app clones the latest commit and records its SHA; use **Update**
on the extension to move to a newer commit.

## Login

Open **Settings → Tools → gmail → Commands** and run `login`. It needs a Google OAuth app's
`CLIENT_ID` and `CLIENT_SECRET`: set them in the extension's **Environment** tab, or pass them
as the command's arguments (`CLIENT_ID CLIENT_SECRET`).

Notes:
- Login grants Gmail and Drive read scope used for Drive attachments.
- Re-run login after scope changes to refresh token permissions.

## API

### Messages
- `listMessages(query?, maxResults?)`
- `listMessageSummaries(query?, maxResults?)`
- `getMessage(messageId)`
- `sendMessage(to, subject, body)`
- `sendHtmlMessage(to, subject, htmlBody)`
- `replyToMessage(messageId, body)`
- `trashMessage(messageId)`
- `untrashMessage(messageId)`

### Labels
- `listLabels()`
- `addLabels(messageId, labelIds)`
- `removeLabels(messageId, labelIds)`

### Drafts
- `createDraft(to, subject, body)`
- `createDraftWithAttachments(to, subject, body, attachments)`
- `createDraftWithDriveAttachments(to, subject, body, attachments)`
- `listDrafts()`

### Attachments
- `listAttachments(messageId)`
- `downloadAttachment(messageId, attachmentId, outputPath)`
- `downloadAttachmentPart(messageId, partId, outputPath)`
- `sendMessageWithAttachments(to, subject, body, attachments)`
- `sendMessageWithDriveAttachments(to, subject, body, attachments)`

### Filters
- `listFilters()`
- `createFilter(criteria, action)`
- `deleteFilter(filterId)`

## Usage

```javascript
// Fast ID-only listing (good for follow-up actions by ID)
const refs = await tools["gmail"].listMessages("is:unread in:inbox", 20);

// Rich inbox preview listing
const previews = await tools["gmail"].listMessageSummaries("is:unread in:inbox", 20);
// previews[0] -> { id, threadId, from, subject, date, snippet }

// For most user-facing "get my emails" style requests, prefer listMessageSummaries.
// Use listMessages when you specifically want reference IDs quickly.

// Send with local file attachments
await tools["gmail"].sendMessageWithAttachments(
  "ops@example.com",
  "Weekly Report",
  "Attached report and export.",
  [
    { path: "/tmp/report.pdf" },
    { path: "/tmp/export.csv", filename: "metrics.csv", mimeType: "text/csv" }
  ]
);

// Send with Google Drive attachments by file ID
await tools["gmail"].sendMessageWithDriveAttachments(
  "ops@example.com",
  "Drive Attachments",
  "Attaching files directly from Drive IDs.",
  [
    { fileId: "1abcDriveFileId" },
    { fileId: "1defDriveFileId", filename: "renamed.pdf" }
  ]
);

// Download attachment from a received message
const parts = await tools["gmail"].listAttachments("18c7f0abc123");
await tools["gmail"].downloadAttachmentPart(
  "18c7f0abc123",
  parts[0].partId,
  "/tmp/downloaded.bin"
);
```

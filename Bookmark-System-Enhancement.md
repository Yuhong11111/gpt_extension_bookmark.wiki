# Bookmark System v2 – Cross-Conversation & Search

This document describes the v2 upgrade of the bookmark system, introducing:

1. Cross-Conversation Bookmarks
2. Bookmark Search

These improvements transform the extension from a per-conversation tool into a scalable knowledge management system.

---

## 1. Cross-Conversation Bookmarks

### Overview

In v1, bookmarks are stored and displayed per conversation only.

In v2, bookmarks can be viewed across all conversations while still preserving clear conversation grouping.

### Goals

- Allow users to view bookmarks from all conversations
- Clearly indicate which conversation each bookmark belongs to
- Improve scalability and organization

---

### UI Structure

Inside the bookmark panel:

[ Current ]
[ Others ]


#### Current
Displays bookmarks from the active conversation only.

#### Others
Displays bookmarks from all other conversations.

Each bookmark must display:

- Conversation title (preferred)
- Conversation ID (fallback)
- Message preview


### Benefits

- Enables global access
- Supports grouping and filtering
- Simplifies future feature expansion
- Makes search implementation easier

---

## 2. Bookmark Search

### Overview

As bookmarks increase, manual scrolling becomes inefficient.

This feature adds a search function within the bookmark panel.

---

### UI

[ 🔍 Search bookmarks... ]


---

### Search Behavior

- Real-time filtering
- Case-insensitive
- Matches:
  - Bookmark text preview
  - Conversation title

---

### Purpose

- Faster retrieval of saved information
- Better usability at scale
- Reduced friction for power users

---

## Summary

Bookmark System v2 upgrades the extension from:

> A per-conversation bookmark tool  

into:

> A scalable, cross-conversation knowledge management system.

Key Improvements:

- Global bookmark visibility
- Clear conversation labeling
- Built-in search functionality
- Improved long-term scalability



# Data Model: Home Hero Page

**Feature**: specs/003-home-hero-page/spec.md
**Date**: 2026-02-08

## Entities

This feature involves only static content with no dynamic data entities. All content is hardcoded in the component.

### Static Content Entities

- **Hero Section**
  - title: string
  - subtitle: string
  - primaryCTA: { text: string, href: string }
  - secondaryCTA: { text: string, href: string }

- **Feature Highlight**
  - title: string
  - description: string
  - icon: string (CSS class or emoji)

- **Navigation Link**
  - text: string
  - href: string
  - variant: 'primary' | 'ghost'

## Relationships

No entity relationships - all content is self-contained within the home page component.

## Validation Rules

- Hero title: Required, max 100 characters
- Feature descriptions: Required, max 200 characters
- All links: Valid internal routes (/login, /register)

## State Management

No client-side state required - static content only.
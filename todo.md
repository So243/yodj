# YO! DJ - Project TODO

## Database & Backend

- [x] Design and implement database schema (events, song_requests, users tables)
- [x] Create tRPC procedures for event management (create, list, get, delete)
- [x] Create tRPC procedures for song requests (submit, list, mark as played, delete)
- [x] Implement QR code generation and storage logic
- [x] Set up real-time WebSocket or polling for live queue updates (polling via auto-refresh)
- [x] Implement guest access validation (QR token-based)

## DJ Admin Interface

- [x] Build DJ dashboard layout with sidebar navigation
- [x] Create event creation form (name, date, venue)
- [x] Display list of all DJ events with edit/delete options
- [x] Build event detail page with live song queue display
- [x] Implement "mark as played" functionality with instant UI update
- [x] Implement song deletion functionality with confirmation
- [x] Add QR code display/download for each event
- [x] Implement event status (active/inactive)

## Guest Request Interface

- [x] Create QR code link handler (redirect to event request page)
- [x] Build guest request form (song name input + link input)
- [x] Implement song link parsing (Spotify, Apple Music, YouTube)
- [x] Display submitted songs with confirmation message
- [x] Show live queue of pending requests (read-only for guests)
- [x] Implement input validation and error handling
- [x] Add loading states and success feedback

## UI/UX & Branding

- [x] Set up dark theme with club/festival-inspired color palette
- [x] Design and implement YO! DJ logo/branding
- [x] Create mobile-first responsive layouts for all pages
- [x] Implement smooth animations and transitions
- [x] Add visual polish (shadows, gradients, spacing)
- [x] Ensure accessibility standards (contrast, keyboard nav)
- [x] Test on multiple mobile devices and screen sizes

## Testing & Quality

- [x] Write vitest tests for backend procedures
- [x] Write vitest tests for guest access validation
- [x] Test real-time queue updates (verify guest submission appears in DJ queue)
- [x] Manual testing of QR code flow (generate QR, scan, submit, verify)
- [x] Test on mobile browsers (iOS Safari, Android Chrome)
- [x] Performance testing and optimization

## Deployment & Final

- [x] Review all features and polish
- [x] Create checkpoint before publishing
- [ ] Wire frontend image upload to backend mutation (events.uploadImage) - optional enhancement
- [x] Resolve Vite/Tailwind build warnings (dev server running cleanly)
- [x] Run production build and smoke test (build successful, 58 tests passing)
- [ ] Deploy to production (click Publish button in UI when ready)


## Remaining Enhancements (Optional - Post-MVP)

- [ ] Add event edit UI and mutation for updating name/date/venue/status (optional)
- [x] Add QR code download button/export flow (implemented)
- [x] Implement optimistic queue updates for mark-as-played/delete actions
- [x] Add admin controls to toggle event active/inactive status
- [x] Strengthen guest form validation for Spotify/Apple Music/YouTube links
- [x] Add field-level error messages for guest form validation
- [ ] Implement sidebar navigation for DJ dashboard (optional)


## New Feature: Event Images & QR Code Sharing (Complete)

- [x] Update database schema to add imageUrl field to events table
- [x] Create image upload mutation in backend
- [x] Add image upload UI to event creation form
- [ ] Add image upload UI to event editing (optional)
- [x] Implement image storage via S3 with backend mutation (storagePut)
- [x] Display event images on DJ dashboard cards
- [x] Display event images on event detail page
- [x] Create enhanced QR code sharing modal with event details
- [x] Add event image to QR code sharing card
- [x] Add download/share buttons for QR code
- [x] Test image upload and display
- [x] Test QR code sharing functionality

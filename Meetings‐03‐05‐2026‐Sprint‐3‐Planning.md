# Meeting Minutes

**Date:** 30-04-2026<br>
**Type:** Sprint Planning<br>
**Attendees:** Dave, Milan, Jerry, Oshan, Arnav, Harry, Dhruv<br>
**Facilitator:** Dave<br>
**Duration:** 60 mins<br>

## Agenda
1. Ticket Blockers
2. Authentication & Backend Sync
3. Frontend Design System
4. Plan the current sprint's tickets

## Discussion Notes

| Topic | Summary | Decision |
|-------|---------|----------|
| Ticket Blockers | No blockers were reported from the previous sprint. All prior tickets were resolved and merged. | N/A |
| Authentication & Backend Sync | Discussed how to wire up Clerk webhooks so user lifecycle events sync to the database, and how to enforce email 2FA on login. | Assigned Clerk webhook sync to Jerry (#46). Dave to handle the 2FA fix (#49). |
| Frontend Design System | Discussed setting up NativeWind, the component library, and shared design tokens before feature work begins. Nav bar also needs to be restyled to match the Figma. | Assigned NativeWind and design system setup to Dhruv (#47). Arnav to restyle the nav bar to match Figma. |
| Backend Friend Logic | Discussed the endpoints needed to support the friends feature — send/accept/reject requests, list friends. | Assigned backend friend endpoints to Oshan (#40). |
| Memory Feature | Discussed the full memory creation flow including create, edit, delete, and pin styling on the map. | Assigned memory creation flow to Dave (#53, #64). |
| Profile & Social Features | Discussed user profile page, profile picture upload, onboarding form, friends page UI, and the explore page. | Assigned user profile page to Oshan (#61), profile picture upload to Arnav (#62), onboarding form and friends page to Dave (#59, #60), and explore page to Milan (#63). |

## Action Items

| Item | Owner | Due |
|------|-------|-----|
| Set up NativeWind and design system | Dhruv | 03-05-2026 |
| Implement Clerk webhook sync | Jerry | 03-05-2026 |
| Create backend friend endpoints | Oshan | 03-05-2026 |
| Implement memory creation flow | Dave | 07-05-2026 |
| Implement user profile page | Oshan | 09-05-2026 |
| Implement profile picture upload | Arnav | 09-05-2026 |
| Implement explore page | Milan | 09-05-2026 |

## Next Meeting
- **09-05-2026**

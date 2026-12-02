# PawCircle — Dogathon 2026

A hackathon MVP for responsible dog ownership through positive reinforcement, shared household responsibilities and supportive social accountability.

## Run locally
Open `index.html` in a browser, or serve this directory:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000. No dependencies, API keys, build step or database.

## Publish on GitHub Pages
In this repository, open **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, select **main** and **/ (root)**, then Save. After GitHub finishes deployment, the standard project URL is https://carlobarone-info.github.io/dogathon-2026/.

## Two-minute demo
1. Open Household and log breakfast, or create a recurring responsibility for a family member. Switch demo roles to request and accept a swap. Assign a task to Unassigned to demonstrate volunteering.
2. Open Breed advice, update Charlie's breed and life stage, and convert the suggested enrichment activity into a training goal.
3. Open Training, record a session linked to the goal, and optionally share it with the training circle. Watch the XP, progress and activity history update.
4. Open Community, cheer or reply to a post, join a circle or event, create a meetup or a shared challenge. New training sessions contribute to that challenge.
5. Open Matching, change owner preferences and compare explainable accountability partner scores. Request a simulated connection and explore breed suggestions.
6. Refresh the browser to demonstrate persistence. Use Reset demo to restore fictional starting data.

## Implemented interaction models
- Household members, role switching, task assignments, recurring care, volunteering, covering another member's task, swap requests, thanks and contribution counts.
- Activity logging, linked training goals, milestones, lifetime XP, daily reward cap and badges.
- Optional accomplishment posts, intentions, help requests/offers, positive reactions and replies.
- Local group membership, shared challenge progress and meetup RSVPs.
- Illustrative breed/life-stage guidance and action conversion.
- Weighted owner matching, match explanations, simulated connection requests and basic breed screening.

## Data and limitations
This is a static, single-browser simulation using localStorage. All community members and initial events are fictional. There is no backend, authentication, synchronization, actual messaging, real invitations, location service, payment or moderation. Role switching is a demo convenience, not access control. Children's activities are not automatically posted, and some external interactions are blocked for child demo roles; real child accounts would need proper consent and permission design. Adults remain responsible for essential dog care.

Breed advice, matching weights and XP rules are illustrative product hypotheses. No medical or adoption recommendation is implied. XP never expires; daily caps are not instructions about how much to train. Care logs remain available after the cap. A completed recurring task is available again on the next local calendar day.

## Architecture
`index.html` contains CSS, seeded data, state management, pure scoring/progress functions, view renderers and event handlers. Persistent data includes household members, tasks, activities, goals, posts, reactions, events, connections and challenge progress. For production, move these entities into a shared database with access controls and server-side validation.

## Validation
JavaScript parsed and core state logic exercised with a lightweight mocked DOM: six screen renders, activity logging, goal progress, optional posts, duplicate task protection, daily XP cap, new challenge baseline, child auto-post protection, score bounds and persistence. Real browser interaction and deployment have not yet been verified.

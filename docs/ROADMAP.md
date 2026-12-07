# Sharpen Hall — Development Roadmap

## Overview

Sharpen Hall will be developed incrementally through independent, manageable milestones.

Each milestone should establish functional and tested capabilities before introducing additional complexity.

Development will proceed alongside the founder's secondary and university education.

No fixed completion deadlines are imposed.

---

## Milestone 00 — Genesis

Status: In progress

Objective: Establish the foundations of Sharpen Hall.

- [x ] Create GitHub repository.
- [x ] Configure .gitignore.
- [x ] Clone repository locally.
- [x ] Establish product documentation.
- [x ] Establish founding principles.
- [x ] Establish preliminary technical architecture.
- [x ] Establish development roadmap.
- [x ] Configure local development environment.
- [x ] Initialise Next.js with TypeScript.
- [x ] Verify local application startup.
- [x ] Create initial stable commit.

Completion criteria:

A documented repository and functional local development environment are established.

---

## Milestone 01 — Tablature Engine

Status: Not started

Objective: Validate the core musical notation technology.

- [ ] Investigate alphaTab capabilities and limitations.
- [ ] Install and configure notation library.
- [ ] Render a hardcoded guitar exercise.
- [ ] Establish a basic structured note representation.
- [ ] Convert structured notes into rendered tablature.
- [ ] Implement visual fret entry.
- [ ] Implement basic note durations.
- [ ] Implement note deletion and modification.
- [ ] Support standard guitar tuning.
- [ ] Implement basic notation playback.
- [ ] Test the editor using original guitar exercises.
- [ ] Document limitations and architectural decisions.

Completion criteria:

A guitarist can create, modify and render a short technical exercise without using external tablature software.

---

## Milestone 02 — Exercise Player

Status: Not started

Objective: Establish a functional practice experience.

- [ ] Implement basic video playback.
- [ ] Display tablature alongside video.
- [ ] Establish exercise demonstration data.
- [ ] Implement slow, medium and fast tempo selection.
- [ ] Implement exercise repetition.
- [ ] Establish manual synchronisation points.
- [ ] Synchronise tablature with video playback.
- [ ] Test playback at different tempos.
- [ ] Test desktop and mobile compatibility.
- [ ] Establish consistent exercise presentation.

Completion criteria:

A guitarist can practise an original exercise using accurate tablature and progressive video demonstrations.

---

## Milestone 03 — Recording and Submission

Status: Not started

Objective: Reduce the effort required to create and publish exercises.

- [ ] Implement video upload workflow.
- [ ] Implement technique selection.
- [ ] Implement difficulty classification.
- [ ] Implement tempo configuration.
- [ ] Implement required exercise metadata.
- [ ] Implement structural submission validation.
- [ ] Implement exercise preview.
- [ ] Establish submission quality standards.
- [ ] Investigate browser-based recording.
- [ ] Investigate metronome and count-in integration.
- [ ] Test the complete exercise creation workflow.

Completion criteria:

A contributor can create a standardised exercise without requiring external video editing software.

---

## Milestone 04 — Database and Authentication

Status: Not started

Objective: Establish persistent application data and secure user accounts.

- [ ] Configure PostgreSQL through Supabase.
- [ ] Establish initial database schema.
- [ ] Configure database migrations.
- [ ] Implement user registration.
- [ ] Implement login and logout.
- [ ] Implement session management.
- [ ] Establish user profiles.
- [ ] Implement exercise persistence.
- [ ] Associate exercises with their contributors.
- [ ] Implement database access controls.
- [ ] Establish exercise publication states.
- [ ] Test permissions and data integrity.

Completion criteria:

Registered users can securely create, retrieve and manage their own exercise records.

---

## Milestone 05 — Discovery

Status: Not started

Objective: Enable efficient discovery of practice material.

- [ ] Build initial homepage.
- [ ] Implement Today's Top Exercise.
- [ ] Implement technique categories.
- [ ] Implement difficulty filters.
- [ ] Implement tempo filters.
- [ ] Implement basic search.
- [ ] Implement recently published exercises.
- [ ] Implement exercise detail pages.
- [ ] Implement exercise bookmarking.
- [ ] Test the discovery-to-practice workflow.

Completion criteria:

Users can efficiently find and begin practising exercises relevant to their technical objectives.

---

## Milestone 06 — Community

Status: Not started

Objective: Establish meaningful community participation.

- [ ] Implement exercise voting.
- [ ] Prevent duplicate voting.
- [ ] Establish initial ranking algorithm.
- [ ] Implement public contributor profiles.
- [ ] Display contributor exercise histories.
- [ ] Establish contributor attribution.
- [ ] Implement useful community feedback mechanisms.
- [ ] Test voting integrity.

Completion criteria:

Users can evaluate exercises and discover contributors based on meaningful community activity.

---

## Milestone 07 — Reputation and Moderation

Status: Not started

Objective: Protect content quality and reward meaningful participation.

- [ ] Implement basic contributor reputation.
- [ ] Establish reputation event records.
- [ ] Implement Genesis Exercise recognition.
- [ ] Implement Founding Contributor recognition.
- [ ] Establish contributor achievement criteria.
- [ ] Implement exercise reporting.
- [ ] Implement administrative review.
- [ ] Implement exercise approval and rejection.
- [ ] Establish copyright reporting procedures.
- [ ] Establish community moderation standards.
- [ ] Test abuse prevention mechanisms.

Completion criteria:

The platform can maintain submission standards, recognise useful contributors and moderate inappropriate content.

---

## Milestone 08 — Founding Era

Status: Not started

Objective: Validate Sharpen Hall with its first community members.

- [ ] Publish the Genesis Exercise.
- [ ] Establish an initial library of original exercises.
- [ ] Complete security review.
- [ ] Complete core functionality testing.
- [ ] Configure a private or limited-access deployment.
- [ ] Invite initial guitarists.
- [ ] Invite potential Founding Contributors.
- [ ] Collect user feedback.
- [ ] Observe practice and contribution behaviour.
- [ ] Identify friction in exercise creation.
- [ ] Refine the standardised exercise format.
- [ ] Resolve critical usability issues.

Completion criteria:

A small community of guitarists can independently discover, practise and contribute exercises.

---

## Milestone 09 — Public Launch

Status: Not started

Objective: Establish Sharpen Hall as a publicly accessible practice platform.

- [ ] Validate application reliability.
- [ ] Confirm hosting and infrastructure requirements.
- [ ] Establish operational cost monitoring.
- [ ] Establish backups and recovery procedures.
- [ ] Establish privacy policy and terms of use.
- [ ] Finalise community guidelines.
- [ ] Verify brand and domain availability.
- [ ] Establish public registration.
- [ ] Establish contributor onboarding.
- [ ] Monitor initial community growth.
- [ ] Evaluate user retention.

Completion criteria:

Sharpen Hall is publicly accessible, operationally sustainable and capable of supporting an expanding community.

---

## Future Development

The following features may be considered after the core platform has been validated:

### Musical functionality

- Advanced tablature editing
- Guitar Pro imports
- Automated workout generation
- Exercise variations
- Additional instrument support
- Advanced playback controls
- Audio analysis

### Community functionality

- Advanced contributor reputation
- Community challenges
- Technique-specific recognition
- Collaborative exercise development
- Trusted community moderators

### Commercial sustainability

- Voluntary supporter memberships
- Unobtrusive advertising
- Sponsorship partnerships
- Sponsored community challenges
- Transparent contributor compensation
- Optional complementary services

These features are not prerequisites for the initial public launch.

---

## Development Rules

- Work on one milestone at a time.
- Define requirements before implementation.
- Test each module before proceeding.
- Avoid unnecessary architectural complexity.
- Maintain clear and readable documentation.
- Commit stable changes regularly.
- Revisit decisions when new evidence becomes available.
- Do not sacrifice core product principles for short-term growth.
- Prioritise education and sustainable development.

The roadmap may evolve as technical discoveries and community feedback establish new priorities.

---

## Development Log

### Genesis

Project established: 7 December 2026.

Initial product concept:

A free, community-powered library of standardised guitar technique exercises, built on the philosophy that iron sharpens iron.

Initial development approach:

Modular, AI-assisted software engineering using a manual chat-based implementation workflow.

Current priority:

Establish project foundations and validate the core tablature technology.


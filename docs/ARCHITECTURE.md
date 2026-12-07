# Sharpen Hall — Technical Architecture

## 1. Overview

Sharpen Hall will be developed as a modular web application.

The architecture should support incremental development, clear separation of responsibilities and long-term maintainability.

The project will initially be developed by a solo developer using AI-assisted software engineering.

The proposed architecture is subject to validation through technical prototypes.

## 2. Engineering Objectives

- Minimise initial development complexity.
- Maintain low infrastructure costs.
- Establish clear module boundaries.
- Prioritise readable and maintainable code.
- Use established technologies where practical.
- Avoid unnecessary dependencies.
- Maintain strong data integrity.
- Protect user information and application security.
- Support future expansion without premature optimisation.

## 3. Proposed Technology Stack

| Component | Technology |
|---|---|
| Primary language | TypeScript |
| Frontend | React |
| Web framework | Next.js |
| Styling | Tailwind CSS |
| Database | PostgreSQL |
| Database infrastructure | Supabase |
| Authentication | Supabase Auth |
| Tablature rendering | alphaTab |
| Browser recording | MediaRecorder API |
| Audio and metronome | Web Audio API |
| Video infrastructure | Cloudflare Stream or equivalent |
| Input validation | Zod |
| Version control | Git |
| Repository hosting | GitHub |
| Development environment | VS Code |
| Application hosting | Vercel or equivalent |
| Unit testing | Vitest |
| End-to-end testing | Playwright |

The proposed stack is not final.

Individual dependencies should be evaluated before integration, particularly alphaTab, video infrastructure and hosting services.

## 4. Architectural Pattern

Sharpen Hall will initially follow a modular monolith architecture.

The application will maintain a single primary codebase with internally separated functional modules.

Each module should have a clearly defined purpose and interface.

Microservices, distributed infrastructure and other complex architectural patterns should not be introduced unless justified by demonstrated requirements.

## 5. Repository Structure

The initial application structure will develop towards the following:

```text
sharpen-hall/
├── README.md
├── .gitignore
├── package.json
├── tsconfig.json
├── next.config.ts
├── docs/
│   ├── PRODUCT.md
│   ├── PRINCIPLES.md
│   ├── ARCHITECTURE.md
│   └── ROADMAP.md
├── public/
└── src/
    ├── app/
    ├── components/
    ├── modules/
    │   ├── tablature/
    │   ├── player/
    │   ├── recording/
    │   ├── exercises/
    │   ├── authentication/
    │   ├── discovery/
    │   ├── voting/
    │   ├── reputation/
    │   └── moderation/
    └── lib/
```

Additional directories should be introduced only when required.

The repository should not contain unnecessary empty modules or speculative infrastructure.

## 6. Core Modules

### 6.1 Tablature

Responsibilities:

- Represent musical notes as structured data.
- Provide a basic visual tablature editor.
- Render guitar tablature.
- Support rhythmic information.
- Validate musical input.
- Integrate with alphaTab or an equivalent notation engine.

This module represents a major technical risk and should be prototyped early.

### 6.2 Exercise Player

Responsibilities:

- Display video demonstrations.
- Display corresponding tablature.
- Provide tempo selection.
- Support exercise repetition.
- Synchronise notation with video playback.

The player should provide a consistent experience across all published exercises.

### 6.3 Recording

Responsibilities:

- Accept recorded video demonstrations.
- Support browser-based recording where practical.
- Provide metronome and count-in functionality.
- Associate demonstrations with tempos.
- Establish video synchronisation information.

The initial implementation may rely on prerecorded video uploads and manually specified synchronisation points.

### 6.4 Exercises

Responsibilities:

- Create exercise records.
- Retrieve exercises.
- Update authorised exercise information.
- Manage exercise publication states.
- Associate tablature, video and contributor information.
- Validate structural submission requirements.

### 6.5 Authentication

Responsibilities:

- User registration.
- User login and logout.
- Session management.
- Account permissions.
- Protected application operations.

Authentication should rely on established libraries and services rather than custom authentication mechanisms.

### 6.6 Discovery

Responsibilities:

- Technique categorisation.
- Search.
- Difficulty filtering.
- Tempo filtering.
- Featured exercises.
- Community rankings.

Initial ranking methods should be simple, interpretable and resistant to obvious manipulation.

### 6.7 Voting

Responsibilities:

- Record community evaluations.
- Prevent duplicate voting.
- Maintain rating information.
- Provide information for exercise ranking.

Voting integrity should be enforced at both application and database levels.

### 6.8 Reputation

Responsibilities:

- Contributor recognition.
- Community achievements.
- Founding Contributor distinctions.
- Reputation events.
- Future contributor reward eligibility.

Financial compensation is outside the initial scope of this module.

### 6.9 Moderation

Responsibilities:

- Exercise approval.
- User reports.
- Content review.
- Copyright-related reports.
- Administrative actions.
- Enforcement of community standards.

## 7. Tablature Data Architecture

Tablature should be represented as structured musical data rather than exclusively as images or plain text.

The internal representation should eventually accommodate:

- String number
- Fret number
- Note duration
- Note position
- Tempo
- Time signature
- Tuning
- Rests
- Chords
- Relevant articulations

The initial editor should support a deliberately limited subset of musical notation.

Additional notation capabilities should be introduced as required by actual exercises.

The internal data model should remain reasonably independent of the rendering library.

A conversion layer may translate structured exercise data into alphaTex or another supported notation format.

## 8. Video and Tablature Separation

Video demonstrations and tablature should be stored separately.

The application should combine them within the exercise player.

This separation enables:

- Consistent presentation
- Independent tablature rendering
- Multiple demonstrations using the same notation
- Adjustable playback
- Exercise repetition
- Future interactive functionality

Synchronisation should initially rely on known tempos and manually established timing information.

More sophisticated timing mechanisms may be introduced after validating the basic implementation.

## 9. Preliminary Database Model

Potential relational entities include:

| Entity | Purpose |
|---|---|
| profiles | Public user information |
| exercises | Core exercise records |
| techniques | Technique categories |
| exercise_techniques | Exercise-category relationships |
| tablatures | Structured musical notation |
| demonstrations | Video, tempo and synchronisation information |
| votes | Community evaluations |
| bookmarks | Saved exercises |
| reports | Moderation reports |
| reputation_events | Contributor reputation history |

This database model is preliminary.

Detailed schemas and relationships should be established during database implementation.

## 10. Security

Security must be considered throughout development.

Core requirements include:

- Server-side input validation.
- Appropriate database access controls.
- Row-level security where applicable.
- Secure authentication.
- Ownership verification before modifying user content.
- Rate limiting for abuse-sensitive operations.
- Protection against duplicate voting.
- Validation of uploaded media.
- Safe handling of environment variables.
- Appropriate dependency maintenance.

No API keys, passwords, database credentials or other secrets should be committed to GitHub.

TypeScript provides compile-time type checking but does not replace runtime validation or security controls.

## 11. Development Workflow

Development will initially follow a manual, chat-based AI-assisted workflow.

For each module:

1. Define requirements.
2. Establish interfaces and expected behaviour.
3. Identify relevant existing files.
4. Generate implementation incrementally.
5. Review and paste code into the local repository.
6. Run the application locally.
7. Test expected and unexpected behaviour.
8. Resolve errors.
9. Commit stable changes.
10. Update relevant documentation.

AI-generated code should not be accepted without review.

The developer should maintain an understanding of each module's purpose, behaviour and dependencies.

## 12. Engineering Conventions

- Use strict TypeScript.
- Prefer explicit and readable code.
- Keep functions focused on clear responsibilities.
- Avoid duplicating business logic.
- Maintain consistent naming conventions.
- Separate presentation from business logic where practical.
- Avoid speculative abstractions.
- Introduce dependencies only when justified.
- Test important application behaviour.
- Document significant architectural changes.

## 13. Version Control

GitHub will serve as the permanent source of truth for the codebase.

Development should use small, meaningful commits.

Commit messages should clearly describe the implemented change.

Stable functionality should be committed before undertaking significant changes.

Sensitive information, generated build output and installed dependencies should remain excluded from version control.

## 14. Infrastructure Costs

The application should remain inexpensive to operate during early development.

Managed infrastructure and free development tiers may be used where appropriate.

Video storage and delivery are expected to represent significant variable costs as the platform grows.

Hosting providers, service limits, commercial usage restrictions and pricing should be verified before deployment.

Infrastructure should scale in response to demonstrated usage.

## 15. Technical Risks

The primary technical uncertainties are:

- Ease of tablature creation.
- Suitability of the notation rendering library.
- Accurate video and tablature synchronisation.
- Browser recording compatibility.
- Audio and video recording latency.
- Contributor submission friction.
- Video storage and delivery costs.
- Content moderation requirements.

These risks should be addressed through focused prototypes rather than assumptions.

## 16. Initial Technical Objective

Before developing the full social platform, establish a working proof of concept that can:

1. Represent a short guitar exercise as structured musical data.
2. Render accurate tablature.
3. Allow basic visual note entry.
4. Display a recorded demonstration.
5. Synchronise the demonstration with the corresponding tablature.

The project should proceed to broader application development once the core music technology has been sufficiently validated.

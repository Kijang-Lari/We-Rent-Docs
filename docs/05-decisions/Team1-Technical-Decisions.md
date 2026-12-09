# Team 1 — Technical Decisions

This document records the technical decisions presented by WeRent Team 1.

## 1. Repository Strategy

**Decision:** Polyrepo

Frontend, Backend, and Documentation are maintained in separate repositories.

## 2. Real-Time Update Mechanism

**Decision:** Polling

- Frontend requests the latest review summary periodically.
- Polling interval: 10 seconds.
- The same review summary API is used to retrieve updated data.
- Updates may have a delay of up to approximately 10 seconds.

## 3. Fit Feedback

**Decision:** Fit feedback is optional (nullable).

Reviews without fit feedback are still included in the total review count but excluded from the fitting distribution.

## 4. Overall Fitting Tie Condition

**Decision:** Use `MIXED`.

When two or more fitting categories have the same highest count, the overall fitting result is `MIXED`.

The fitting distribution remains visible.

## 5. API Response Contract

**Decision:** Use the Frontend API contract presented by Team 1.

The review summary response includes:

- `reviewCount`
- `fitSummary.totalResponses`
- `fitSummary.overallFit`
- `fitSummary.distribution`

The distribution contains:
- `runsSmall`
- `trueToSize`
- `runsLarge`

Each category provides its count and percentage.

## 6. Frontend and Backend Responsibilities

**Frontend**
- Display review count.
- Display overall fitting.
- Display fitting distribution.
- Handle loading, empty, and error states.
- Poll the review summary API.

**Backend**
- Calculate total review count.
- Aggregate fitting feedback.
- Calculate distribution counts and percentages.
- Return the latest review summary.

## 7. Technology Direction

The project presentation describes the following stack:

**Frontend**
- Next.js
- React
- Tailwind CSS

**Backend**
- NestJS
- Prisma ORM
- PostgreSQL

The project implementation brief requires framework and technology choices to receive SDC approval. This document records the direction presented by the team; it does not independently establish that approval has been granted.

## Reference

- `Team1-Project-Presentation.pdf`
- `Revou Project PRD Implementation.docx`

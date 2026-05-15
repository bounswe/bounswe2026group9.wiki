#Demo — Reflections

This page reflects on the feedback received during and after the demo and lists concrete takeaways.

## What Went Well

- The draft-recovery flow (Emir Demir accidentally quitting the event creation page and continuing from drafts) resonated strongly with the audience. Suzan hoca and all 3 TAs responded positively, confirming that resilient, user-forgiving UX is a strength worth highlighting in future demos.

## Presentation Delivery

- **Visibility:** We were asked to zoom in to the website for a better view. In future demos we should pre-configure browser zoom and font sizes so content is legible from the back of the room.
- **Audibility:** We were asked to speak louder twice. We should consciously project our voices and, if available, use a microphone or assign a delivery checkpoint to each presenter.
- **Scenario realism:** Suzan hoca questioned why a 5-star rating was given to the event in our scenario. Demo scenarios should use believable, varied data rather than maxed-out values, and we should be ready to justify the data we show.

## Technical Feedback & Action Items

- **QR code reuse (TA1):** We confirmed QR codes are one-time use, but were asked what happens on a second attempt. We need to clearly define and demonstrate the second-use behavior (e.g., an explicit "already used / invalid" message and rejection), and surface this in the UI.
- **Recommendation method transparency (TA2):** The suggestion engine is based on the categories of the user's previously attended events. We should document this method clearly and be prepared to explain it concisely.
- **Negative feedback in recommendations (Suzan hoca):** Currently there is no mechanism to stop recommending a genre the user disliked. A way for users to express negative preference (e.g., "not interested" / dislike) that feeds back into the recommendation algorithm would have been a valuable enhancement.

## Lessons Learned

1. Explicit handling and user-facing messaging for reused (already-consumed) QR codes would have made the flow clearer.
2. A negative-preference signal to down-rank or exclude disliked event genres would have improved the recommendations.
3. Demo presentation practices should be standardized: pre-set zoom/font size, voice projection, and realistic demo data.
4. The recommendation algorithm should be documented so it can be explained quickly and consistently.

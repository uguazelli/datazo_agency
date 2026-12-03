# Datazo client workflow prompts

Open the agency project in your LLM workspace. For the stages you need, paste the corresponding prompt and supply the client path and campaign path when known. The saved brief and project files carry decisions from one stage to the next.

| Step | Prompt | Output to carry forward |
| --- | --- | --- |
| 01 | [Client intake](01%20-%20client_intake.md) | Client brief and confirmed local and Canva locations |
| 02 | [Brand design](02%20-%20brand_design.md) | Approved brand guidelines, tokens, and Canva brand link when available |
| 03 | [Creative trend research](03%20-%20creative_trend_research.md) | Dated Markdown and JSON reports with recommendation IDs |
| 04 | [Campaign plan](04%20-%20campaign_plan.md) | Approved brief with planned posts, scripts, and tool choices |
| 05 | [Prepare media assets](05%20-%20prepare_media_assets.md) | Original and prepared media with licenses or permissions recorded |
| 06 | [Produce Canva posts](06%20-%20canva_posts.md) | Editable Canva designs, exports, and captions |
| 07 | [Produce Reels](07%20-%20reels.md) | Editable video sources, captions, cover, and exported Reel |
| 08 | [Review and deliver](08%20-%20review_and_delivery.md) | Reviewed versions and release status |
| 09 | [Review performance](09%20-%20performance_review.md) | Results and one change to test in the next campaign |

**New client.** Start at 01 and reuse an existing approved brand at 02 if they already have one. Skip any production format outside the scope.

**Returning client.** Start at 04 with the saved client brief, brand and masters. Run 03 when you need a fresh angle or your references are stale. Run 05 only if you need new or prepared media. Once the assets and brief are ready, 06 and 07 are independent.

**Simple revisions.** Use 06 or 07 with the existing campaign path and the exact change requested. Return to 04 only if the goal, offer, format, budget, or audience changes materially.

Write internal briefs, brand guidelines, and reports in English. Use the client’s agreed language for captions, narration, subtitles, and design copy.

The prompts use Datazo’s default of no new spend. They ask before changing tools, incurring charges, or publishing on the client’s behalf.

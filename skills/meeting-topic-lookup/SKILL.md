---
name: meeting-topic-lookup
description: Find when the lab discussed a topic in past lab or project meeting notes and return the meeting date, time, a short query-specific summary, and the source.
---

# Find a meeting by topic

Use this read-only workflow for questions such as “When did we discuss X?” or requests to find the meeting where a decision was made.

1. Choose the meeting series. An explicit project, meeting series, or channel in the request takes priority over the current Slack channel. If the request leaves the series open and the current channel name is available from Slack context, use a clearly project-specific name as a search hint. Expand hyphenated names and try known project aliases. For example, “When did we discuss the rollout?” in a project channel should start with that project's meeting notes. DMs and general channels such as an operations channel provide no project hint. If only a channel ID is available, use the wording of the request and any established thread context.
2. Discover and call `search_lab_drive` with distinctive topic terms and relevant aliases. Also search for the project or meeting-notes title because compiled notes may not surface on a topic search. Start with the configured lab meeting notes for lab-wide questions. If a channel hint yields no verified match and the request permits a broader search, check other relevant lab Drive notes. Respect explicit series and date limits. Use Slack channel names only to guide the search and verify discussion in the notes.
3. Open candidate notes with `read_lab_file` and follow its pagination as needed. Verify the discussion in the body and connect it to its own dated entry. A matching title, agenda item, or schedule alone does not establish that the topic was discussed.
4. Put the strongest verified match first. Include other distinct meetings only when they materially answer the question. Use the recorded meeting start time and time zone when verified. If the notes omit the time, check an authoritative record for that exact occurrence when available and cite it. Label a schedule-derived time as scheduled. If the time cannot be verified, write “Time unavailable.” Never infer it from the file's modified time or a recurring schedule.

For each verified match, use this Slack format:

```text
*<Meeting title> · <Month D, YYYY> · <time and zone or Time unavailable>*
<One or two sentences about what the notes say on the requested topic. Distinguish decisions from proposals or follow-ups.>
↳ *Source:* <URL|Exact notes title> · <verified entry or section>
```

Omit an unverified section label. If there is no verified match, say which notes or range you checked and disclose any coverage limits. If the notes are inaccessible, say so. Ask for a meeting series or approximate date only if it would help narrow the search.

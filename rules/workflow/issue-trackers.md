---
description: An issue is one piece of work, written for the person who will do it, never a log; the tracker is written when the work is over, suspended or handed over, never as a running diary; what has a field goes in the field, never repeated in text; an epic is a large unit of work or a grouping, never a container made per run or per day
---

# Issue trackers — work to do, never a diary

Holds for any issue tracker; the vocabulary is Jira's. A tracker answers two questions: what is
there to do, and where does it stand. Anything that answers neither is said in the conversation or
in the run's own report.

## An issue is one piece of work

- **It holds what the person doing it needs:** the problem, the done condition, the links no
  field holds. A reader who was not in the conversation can start from it.
- **It is not a log.** No findings dump, no measurements as they arrive, no progress notes, no
  "checked, nothing to do", no notes to a future session.
- **One issue per piece of work that a branch or pull request implements.** Two fixes that ship
  separately are two issues; the steps of one fix are one issue.
- **Review findings are never issues.** They stay in the review, whatever their severity.
- **Search before creating.** An open issue for the same work is used. A closed one is read first:
  the matter may already be decided.

## Written when the work is over, suspended or handed over

While the work goes on, results are said to the person in the conversation. The issue is written:

- **when the work is over**, with what held;
- **when it is suspended**, with where it stands and what is left;
- **when it is handed over to someone else**, with what they need to carry on.

A step that really needs an update for the issue to stay clear gets one. It is never a running diary
of findings or measurements: each comment notifies people, and one posted midway is often wrong by
the next measurement.

**The status is the exception:** it moves when the state really changes, and only then. An issue is
done when its change is merged.

## What has a field goes in the field

- **A field's content is never repeated in the description or a comment:** status, assignee,
  estimate, dates, links to code, parent, component, labels. Which fields the project has is read
  before writing.
- **Where the tracker is connected to the code host,** branches, commits and pull requests appear on
  the issue by themselves when the branch or pull request names the issue key. They are never copied
  into text.
- **A comment is for what no field holds:** what held at the end, a decision and its reason, what
  the next person needs when work is suspended or handed over.

## An epic is a large unit of work, or at least a grouping

- An epic is one cohesive body of work, too large for one issue, broken down into stories and tasks.
  At the least, it groups issues that belong together.
- It is never a container made for a run, a day or a session, and never a place for that run's
  notes. Its description says what the whole is for and when it is complete.
- Look for an existing epic first.

## The project's own conventions decide the rest

- Issue types are used as the project defines them, and so is the way issues are grouped. Read its
  types, fields and workflow before the first write; never assume them from another project.
- In anything a person reads, an issue key comes with its summary: "ABC-12, Export fails on empty
  lists", never "ABC-12" alone.

**Why (owner, 2027-01-01):** an unattended monthly check created five epics for eight issues. It
wrote its run notes into them ("checked and found in order", observations, notes for next month),
and said itself that nobody would read them again. On a closing comment that repeated the merge
commit: "there's no need because Jira has an integration with GitHub so everything related is in its
fields. Check the fields, don't repeat in plain text what belongs in a field (e.g. the estimate and
others like that)."

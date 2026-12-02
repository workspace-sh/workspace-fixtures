# Values at the start

Every value here should become 42 when this opens, and all but the one in the table have a tint. Bold words stay bold, lists stay lists and the table stays a table.

## In a list

- —<!--[kept/end trip/people]--> **people** are coming
- Book the **taxi**
  - —<!--[kept/end trip/people]--> *seats* needed
- [ ] —<!--[kept/end trip/people]--> invitations to send

1. —<!--[kept/end trip/people]--> name badges
2. Print the **menu**

## In text

—<!--[kept/end trip/people]--> **people** starts this paragraph.

The second line of this one starts with a value:
—<!--[kept/end trip/people]--> **people** again.

There are <!--[kept trip/people]-->0<!--[kept/end]--> **people** in the middle of this one.

> —<!--[kept/end trip/people]--> **people** in a quote.

—<!--[kept/end trip/people]--> in an underlined title
---

### —<!--[kept/end trip/people]--> in a heading

## In a table

A value in a table updates, but has no tint and can't be tapped yet.

Guests | Where
-------|------
—<!--[kept/end trip/people]--> **people** | Dublin
A few | Rome

<!--action
{:id :trip/people :on :open
 :fn (fn [] {:keep 42})}
-->

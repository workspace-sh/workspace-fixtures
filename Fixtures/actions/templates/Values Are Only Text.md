# Values are only text

Each value below contains Markdown. It should show exactly as written, with no headings, lists or code made from it, and everything after it should still work. A bare web address is still a link; whether it should be isn't settled.

**An address, over three lines:**

—<!--[kept/end text/address]-->

**Looks like a list:**

—<!--[kept/end text/list]-->

**Looks like a heading:**

—<!--[kept/end text/heading]-->

**Stars, a link and an image:**

- —<!--[kept/end text/marks]-->

**Three backticks and a blank line:**

—<!--[kept/end text/fence]-->

**In a sentence:** it says <!--[kept text/marks]-->...<!--[kept/end]--> here.

This last one still updates: <!--[kept text/last]-->not yet<!--[kept/end]-->

<!--action
{:id :text/address :on :open :fn (fn [] {:keep "12 High Street\nDublin\nIreland"})}
-->

<!--action
{:id :text/list :on :open :fn (fn [] {:keep "- passport\n- charger"})}
-->

<!--action
{:id :text/heading :on :open :fn (fn [] {:keep "# Not a heading"})}
-->

<!--action
{:id :text/marks :on :open :fn (fn [] {:keep "*not bold* [not a link](https://example.org) ![](x.png)"})}
-->

<!--action
{:id :text/fence :on :open :fn (fn [] {:keep "before\n\n```\nafter"})}
-->

<!--action
{:id :text/last :on :open :fn (fn [] {:keep "yes, it updated"})}
-->

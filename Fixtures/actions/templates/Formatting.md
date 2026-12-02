# Formatting

Every value here has a template. Each should look as its label says.

- Plain: <!--[kept fmt/n]-->0<!--[kept/end]--> people
- Bold: <!--[kept fmt/n :as [:strong value]]-->0<!--[kept/end]--> people
- Italic: <!--[kept fmt/n :as [:em value]]-->0<!--[kept/end]--> people
- Bold and italic: <!--[kept fmt/n :as [:strong [:em value]]]-->0<!--[kept/end]--> people
- Struck through: <!--[kept fmt/n :as [:del value]]-->0<!--[kept/end]--> people
- Code: <!--[kept fmt/n :as [:code value]]-->0<!--[kept/end]--> people
- Subscript and superscript: <!--[kept fmt/n :as [:span "H" [:sub 2] "O, x" [:sup value]]]-->0<!--[kept/end]-->
- A link: <!--[kept fmt/hotel]-->0<!--[kept/end]-->
- Its price: <!--[kept fmt/hotel :as :price]-->0<!--[kept/end]-->
- Several parts: <!--[kept fmt/hotel :as [:span [:strong price] ", " rooms " rooms left"]]-->0<!--[kept/end]-->
- A choice: <!--[kept fmt/hotel :as (if (< rooms 5) [:strong "nearly full"] "plenty of room")]-->0<!--[kept/end]-->
- A list, as commas: take <!--[kept fmt/list :as [:ul value]]-->0<!--[kept/end]--> to Rome

## Starting a line

—<!--[kept/end fmt/n :as [:strong value]]--> **people** start this paragraph.

- —<!--[kept/end fmt/n :as [:em value]]--> people start this bullet
- [ ] —<!--[kept/end fmt/n :as [:strong value]]--> people start this tick box

> —<!--[kept/end fmt/n :as [:strong value]]--> people start this quote

### —<!--[kept/end fmt/n]--> people start this heading

## Data is only text

This should show its stars and brackets: <!--[kept fmt/text :as [:em value]]-->0<!--[kept/end]-->

## A mistake

The next value stays as it is, faded: <!--[kept fmt/n :as [:stong value]]-->unchanged<!--[kept/end]-->

<!--action
{:id :fmt/n :on :open
 :fn (fn [request env ctx] {:keep 42})}
-->

<!--action
{:id :fmt/hotel :on :open
 :as {:default [:a {:href web} name]
      :price   [:strong price]}
 :fn (fn [request env ctx]
       {:keep {:name "The Harbour" :web "https://example.org/harbour" :price "€420" :rooms 3}})}
-->

<!--action
{:id :fmt/list :on :open
 :fn (fn [request env ctx] {:keep ["passport" "charger" "rain jacket"]})}
-->

<!--action
{:id :fmt/text :on :open
 :fn (fn [request env ctx] {:keep "*stars* and [brackets](x)"})}
-->

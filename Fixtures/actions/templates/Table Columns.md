# Table columns

The Cost column is filled by the marker under the table: 42 a night. The cells hold nothing but their text.

| City   | Nights | Cost |
|--------|-------:|-----:|
| Dublin | 3      |      |
| Rome   | 2      |      |
| Kyoto  | 5      |      |

<!--[kept trip/cost :column "Cost" :as [:strong value]]-->

Only one cell, in the row that says Total:

| What   | Amount |
|--------|--------|
| Food   | 120    |
| Trains | 64     |
| Total  |        |

<!--[kept trip/total :column "Amount" :row "Total"]-->

This one has a mistake in its column's name, so its table stays as it is.

| A | B |
|---|---|
| 1 |   |

<!--[kept trip/total :column "Bee"]-->

<!--action
{:id :trip/cost :on :open
 :fn (fn [{:keys [Nights]} env ctx]
       {:keep (env/format :currency (* 42 (parse-number Nights)))})}
-->

<!--action
{:id :trip/total :on :open
 :fn (fn [request env ctx] {:keep 184})}
-->

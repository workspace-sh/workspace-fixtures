# Lists and blocks

Each block below is made from data by a template. The text between them is ordinary.

## A bulleted list

<!--[kept trip/items :as [:ul (for [i items] [:li [:strong (:name i)] ", " (:kg i) " kg"])]]-->
<!--[kept/end]-->

## A numbered list

<!--[kept trip/items :as [:ol (for [i items] (:name i))]]-->
<!--[kept/end]-->

## Tick boxes

<!--[kept trip/items :as [:ul (for [i items] [:li {:checked (:packed i)} (:name i) (when (> (:kg i) 5) " (heavy)")])]]-->
<!--[kept/end]-->

## A list in a list

<!--[kept trip/plan]-->
<!--[kept/end]-->

## A table

<!--[kept trip/items :as [:table [:tr [:th "Thing"] [:th {:align :right} "kg"]] (for [i items] [:tr [:td [:strong (:name i)]] [:td (:kg i)]])]]-->
<!--[kept/end]-->

## A quote, an alert and code

<!--[kept trip/items :as [:blockquote "Take " (count items) " things."]]-->
<!--[kept/end]-->

<!--[kept trip/items :as [:blockquote {:alert :warning} "One bag is " [:strong "12 kg"] "."]]-->
<!--[kept/end]-->

<!--[kept trip/items :as [:pre {:lang "text"} (str "total " (sum (map :kg items)) " kg")]]-->
<!--[kept/end]-->

## After text

Packing list: <!--[kept trip/items :as [:ul (map :name items)]]--><!--[kept/end]-->

- Bag: <!--[kept trip/items :as [:ul (map :name items)]]--><!--[kept/end]-->
- Book a taxi

## A whole section

<!--[kept trip/items :as [:div [:h3 "Packing for Dublin"] [:p "Total: " [:strong (sum (map :kg items)) " kg"]] [:hr] [:details [:summary "What to pack"] [:ul (map :name items)]]]]-->
<!--[kept/end]-->

The end: this line is ordinary text, and nothing above should have changed it.

<!--action
{:id :trip/items :on :open
 :fn (fn [request env ctx] {:keep {:items [{:name "Passport" :kg 0.1 :packed true} {:name "Suitcase" :kg 12 :packed false} {:name "Camera" :kg 1.4 :packed false}]}})}
-->

<!--action
{:id :trip/plan :on :open
 :as [:ul (for [d days] [:li [:strong (:city d)] [:ul (:todo d)]])]
 :fn (fn [request env ctx]
       {:keep {:days [{:city "Dublin" :todo ["Book of Kells" "Howth"]}
                      {:city "Rome" :todo ["Pantheon"]}]}})}
-->

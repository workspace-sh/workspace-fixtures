# Actions: a guide

How to write a Workspace action in a Markdown document. The values with a tint below are live: each is made by the action shown above it.

**Needs your permission:** only section 5 (files) and section 6 (the web). Everything else uses only this document.

**What "works on iPhone" means here:** it's in the build on your phone. The last section lists what is only planned.

## 1. The two parts

An action lives in a comment, usually at the end of the document. A value says where its result goes.

```markdown
There are <!--[kept guide/hello]-->0<!--[kept/end]--> **people** coming.

<!--action
{:id :guide/hello
 :on :open
 :fn (fn [] {:keep 42})}
-->
```

There are <!--[kept guide/hello]-->0<!--[kept/end]--> **people** coming.

| Part | Means |
|---|---|
| `:id` | Its name. Values use it without the first colon |
| `:on` | When it runs. Leave it out and it runs on a tap |
| `:fresh` | How long a value is good for |
| `:needs` | What it may reach outside the document |
| `:fn` | What it does |

The function may take up to three things: `(fn [request env ctx] ...)`. `request` is the value's inputs, `env` is what it can ask for, and `ctx` is about this run. Use `_` for one you don't need.

## 2. Where a value goes

**In the middle of a line:** a comment each side.

```markdown
There are <!--[kept guide/hello]-->0<!--[kept/end]--> people.
```

**At the start of a line:** one comment, after it. Write a dash for one that hasn't run.

```markdown
- —<!--[kept/end guide/hello]--> **people** are coming
- [ ] —<!--[kept/end guide/hello]--> invitations to send
> —<!--[kept/end guide/hello]--> people, in a quote
```

- —<!--[kept/end guide/hello]--> **people** are coming
- [ ] —<!--[kept/end guide/hello]--> invitations to send

> —<!--[kept/end guide/hello]--> people, in a quote

**With inputs:** one action, used in several places.

```markdown
Day one: <!--[kept guide/cost {:items [12 30]}]-->0<!--[kept/end]-->
Day two: <!--[kept guide/cost {:items [8 4 20]}]-->0<!--[kept/end]-->
```

```clojure
{:id :guide/cost
 :on :open
 :fn (fn [{:keys [items]} env ctx]
       {:keep (env/format :currency (sum items))})}
```

Day one: <!--[kept guide/cost {:items [12 30]}]-->0<!--[kept/end]-->

Day two: <!--[kept guide/cost {:items [8 4 20]}]-->0<!--[kept/end]-->

**What Workspace adds when it runs:** the time, and six letters on a value that starts its line. You never write these yourself. The letters notice when someone types in that value; it then stops updating until you tap it and choose Reconnect.

```markdown
There are <!--[kept guide/hello :at #inst "2026-11-29T19:30:00Z"]-->42<!--[kept/end]--> people.
- 42<!--[kept/end guide/hello :at #inst "2026-11-29T19:30:00Z" :check jfcwqb]--> people
```

**Don't put** a value in code or a link's address, or an action between table rows, inside a paragraph, or at the start of a line of text. In a list, indent an action under a bullet.

## 3. When it runs

### When the document opens

```clojure
{:id :guide/open
 :on :open
 :fn (fn [_ env ctx] {:keep (env/now)})}
```

Opened: <!--[kept guide/open]-->not yet<!--[kept/end]-->

### When it opens, but not too often

`{:minutes 2}` is two minutes, `{:hours 6}` six hours, `{:days 1}` a day.

```clojure
{:id :guide/fresh
 :on :open
 :fresh {:minutes 2}
 :fn (fn [_ env ctx] {:keep (env/now)})}
```

At most every two minutes: <!--[kept guide/fresh]-->not yet<!--[kept/end]-->

### When you tap it

```clojure
{:id :guide/tap
 :on :tap
 :fn (fn [_ env ctx] {:keep (str "tapped at " (env/now))})}
```

Tap: <!--[kept guide/tap]-->tap me<!--[kept/end]-->

### On a schedule, while the document is open

A standard cron string, in UTC:

```clojure
{:id :guide/minute
 :on [:cron "* * * * *"]
 :fn (fn [_ env ctx] {:keep (env/now)})}
```

Every minute: <!--[kept guide/minute]-->not yet<!--[kept/end]-->

Or written out, in a time zone. This one is 9 in the morning, Monday to Friday:

```clojure
{:id :guide/weekday
 :on [:cron {:minute 0 :hour 9 :weekday [:mon :tue :wed :thu :fri]}
      :tz "Europe/London"]
 :fn (fn [_ env ctx] {:keep (env/now)})}
```

Weekdays at 9: <!--[kept guide/weekday]-->not yet<!--[kept/end]-->

Use `:tz :local` for each person's own time zone.

### Once, at a moment

```clojure
{:id :guide/once
 :on [:at "2027-01-01T00:00:00+00:00[Europe/London]"]
 :fn (fn [_ env ctx] {:keep "Happy new year"})}
```

At midnight on 1 January 2027: <!--[kept guide/once]-->not yet<!--[kept/end]-->

### When a file changes

See section 5.

## 4. Kept or live

| Result | Means |
|---|---|
| `{:keep x}` | Saved in the document, for everyone |
| `{:show x}` | Drawn on this device only, never saved |
| Both | Saves one, draws the other |

```clojure
{:id :guide/live
 :on :open
 :fn (fn [_ env ctx]
       {:keep "this is saved"
        :show "this is only on your screen"})}
```

Live: <!--[kept guide/live]-->not yet<!--[kept/end]-->

A value is only ever text. Its line breaks are kept, and any Markdown in it shows as written.

```clojure
{:id :guide/address
 :on :open
 :fn (fn [] {:keep "12 *High* Street\nDublin"})}
```

—<!--[kept/end guide/address]-->

## 5. Reading files

It must name each file. The file sits beside the document. These ask first. Change `Packing.txt` and the value follows.

```clojure
{:id :guide/packing
 :on [:change "Packing.txt"]
 :needs {:read ["Packing.txt"]}
 :fn (fn [_ env ctx] {:keep (env/read "Packing.txt")})}
```

Packing: <!--[kept guide/packing]-->not read yet<!--[kept/end]-->

A `.table` arrives as rows:

```clojure
{:id :guide/budget
 :on [:change "Budget.table"]
 :needs {:read ["Budget.table"]}
 :fn (fn [_ env ctx]
       (let [rows (:rows (env/read "Budget.table"))]
         {:keep (str (env/format :currency (sum (map :amount rows)))
                     " in " (count rows) " rows")}))}
```

Budget: <!--[kept guide/budget]-->not read yet<!--[kept/end]-->

| File | Arrives as |
|---|---|
| Markdown, plain text | Its text |
| JSON, JSON Canvas | Its data |
| `.table` | `:fields` and `:rows` |

## 6. The web

It must name each site. This asks first.

```clojure
{:id :guide/place
 :on :open
 :fresh {:days 1}
 :needs {:fetch ["nominatim.openstreetmap.org"]}
 :fn (fn [{:keys [q]} env ctx]
       (let [r (first (env/fetch "https://nominatim.openstreetmap.org/search"
                                 {:q q :format "json" :limit 1}))]
         {:keep (str (:lat r) ", " (:lon r))}))}
```

Dublin: <!--[kept guide/place {:q "Dublin"}]-->not looked up yet<!--[kept/end]-->

## 7. The last value

After the first run, `(:last ctx)` is the value kept now, as text, and `(:last-at ctx)` is when. This counts its own runs:

```clojure
{:id :guide/counter
 :on :tap
 :fn (fn [_ env ctx]
       {:keep (+ 1 (or (parse-number (or (:last ctx) "0")) 0))})}
```

Taps: <!--[kept guide/counter]-->0<!--[kept/end]-->

| In `ctx` | Holds |
|---|---|
| `:trigger` | What ran it |
| `:action` | Its name |
| `:place` | Which value this run is for |
| `:last`, `:last-at` | The last value, and when |
| `:slot` | The moment a scheduled run is for |
| `:locale` | The language and region |

## 8. Everything the language has

Every result here came from running it.

### Deciding

| Write | Gives |
|---|---|
| `(let [a 2 b 3] (+ a b))` | `5` |
| `(if (> 3 2) "yes" "no")` | `yes` |
| `(when (> 3 2) "yes")` | `yes` |
| `(do 1 2)` | `2` |
| `(and true 5)` | `5` |
| `(or nil "fallback")` | `fallback` |
| `((fn [x] (+ x 1)) 4)` | `5` |

### Comparing

| Write | Gives |
|---|---|
| `(= 1 1)` | `true` |
| `(not= 1 2)` | `true` |
| `(< 1 2)` | `true` |
| `(> 1 2)` | `false` |
| `(<= 2 2)` | `true` |
| `(>= 1 2)` | `false` |
| `(not true)` | `false` |
| `(nil? nil)` | `true` |
| `(empty? [])` | `true` |
| `(string? "hi")` | `true` |
| `(number? 3)` | `true` |
| `(map? {:a 1})` | `true` |
| `(vector? [1])` | `true` |

### Numbers

| Write | Gives |
|---|---|
| `(+ 2 3)` | `5` |
| `(- 10 4)` | `6` |
| `(* 6 7)` | `42` |
| `(/ 9 2)` | `4.5` |
| `(sum [1 2 3])` | `6` |
| `(min 4 2 9)` | `2` |
| `(max 4 2 9)` | `9` |
| `(round 3.6)` | `4` |
| `(round 3.14159 2)` | `3.14` |
| `(parse-number "42")` | `42` |

### Lists

| Write | Gives |
|---|---|
| `(vector 1 2)` | `1, 2` |
| `(count ["a" "b" "c"])` | `3` |
| `(first ["a" "b"])` | `a` |
| `(second ["a" "b"])` | `b` |
| `(last ["a" "b" "c"])` | `c` |
| `(rest ["a" "b" "c"])` | `b, c` |
| `(nth ["a" "b" "c"] 1)` | `b` |
| `(concat [1 2] [3])` | `1, 2, 3` |
| `(range 5)` | `0, 1, 2, 3, 4` |
| `(map (fn [n] (* n 2)) [1 2 3])` | `2, 4, 6` |
| `(filter (fn [n] (> n 1)) [1 2 3])` | `2, 3` |
| `(reduce + [1 2 3])` | `6` |
| `(reduce + 0 [1 2 3])` | `6` |

### Named data

| Write | Gives |
|---|---|
| `(hash-map :a 1)` | `{:a 1}` |
| `(:city {:city "Rome"})` | `Rome` |
| `(get {:city "Rome"} :city)` | `Rome` |
| `(get {:city "Rome"} :country "Italy")` | `Italy` |
| `(get-in {:trip {:city "Rome"}} [:trip :city])` | `Rome` |
| `(assoc {:a 1} :b 2)` | `{:a 1 :b 2}` |
| `(contains? {:a 1} :a)` | `true` |
| `(keys {:a 1 :b 2})` | `[:a :b]` |
| `(vals {:a 1 :b 2})` | `1, 2` |

### Text and formatting

Currency, numbers and dates follow the device's settings. These are British.

| Write | Gives |
|---|---|
| `(str "Total: " 42)` | `Total: 42` |
| `(env/now)` | `2026-11-29T19:30:00.000Z` |
| `(env/format :currency 12.5)` | `£12.50` |
| `(env/format :number 1234567)` | `1,234,567` |
| `(env/format :date "2026-12-01")` | `1 Dec 2026` |

## 9. When it goes wrong

The value stays as it was, faded. The reason is one of these:

| Reason | Means |
|---|---|
| `:offline` | No connection |
| `:timeout` | It took too long |
| `:denied` | The person or the app said no |
| `:refused` | It asked for something not in `:needs`, or not allowed here |
| `:limit` | It tried to make something too large |
| `:error` | A request failed |
| `:failed` | A mistake in the action |

This one misspells `count` on purpose:

```clojure
{:id :guide/typo
 :on :open
 :fn (fn [] {:keep (cuont [1 2 3])})}
```

Typo: <!--[kept guide/typo]-->it stays like this, faded<!--[kept/end]-->

## 10. How a value looks

A template in `:as` makes formatting, lists and tables. It can be in the marker, or in the action for every value it fills. *Formatting*, *Lists and Blocks* and *Table Columns*, beside this file, have every kind.

```markdown
There are <!--[kept guide/hello :as [:strong value]]-->**42**<!--[kept/end]--> people.
```

There are <!--[kept guide/hello :as [:strong value]]-->0<!--[kept/end]--> people.

| Text | Template |
|---|---|
| Bold, italic, struck through | `[:strong x]` `[:em x]` `[:del x]` |
| Subscript, superscript, underline | `[:sub x]` `[:sup x]` `[:ins x]` |
| Code | `[:code x]` `[:pre {:lang "js"} x]` |
| Link, image | `[:a {:href to} x]` `[:img {:src file :alt "x"}]` |
| Heading, paragraph, break, divider | `[:h2 x]` `[:p x]` `[:br]` `[:hr]` |
| Quote, alert | `[:blockquote x]` `[:blockquote {:alert :note} x]` |
| Lists, tick boxes | `[:ul [:li x]]` `[:ol [:li x]]` `[:li {:checked true} x]` |
| Table | `[:table [:tr [:th x]] [:tr [:td y]]]` |
| Collapsed section | `[:details [:summary x] y]` |
| For each, only if | `(for [i items] x)` `(when test x)` |

A whole column of a table is one marker under it:

```markdown
<!--[kept trip/cost :column "Cost" :as [:strong value]]-->
```

## 11. What works where

| | In the spec | Engine | iPhone |
|---|---|---|---|
| Open, tap, schedule, moment, file change | Yes | Yes | Yes |
| Keep and show, files, the web (reading) | Yes | Yes | Yes |
| Values that start a line, Reconnect | Yes | Yes | Yes |
| Templates, table columns | Yes | Yes | Yes, with no tint on blocks and cells |
| Running in a canvas or a table file | Yes | Yes | No |
| An edit to a field (`[:edit "isbn"]`) | Yes | Yes | No |
| Sending to the web (POST and others) | Yes | Not tried here | Not tried here |
| Where this device is, asking a question | Yes | Yes | Always denied |
| Splitting text, patterns | Issues #115, #116 | No | No |
| Math, footnotes, embeds | Reserved | No | No |
| Writing other files | Proposed | No | No |
| A workspace's own actions | Not designed | No | No |

<!--action
{:id :guide/cost
 :on :open
 :fn (fn [{:keys [items]} env ctx]
       {:keep (env/format :currency (sum items))})}
-->

<!--action
{:id :guide/open
 :on :open
 :fn (fn [_ env ctx] {:keep (env/now)})}
-->

<!--action
{:id :guide/fresh
 :on :open
 :fresh {:minutes 2}
 :fn (fn [_ env ctx] {:keep (env/now)})}
-->

<!--action
{:id :guide/tap
 :on :tap
 :fn (fn [_ env ctx] {:keep (str "tapped at " (env/now))})}
-->

<!--action
{:id :guide/minute
 :on [:cron "* * * * *"]
 :fn (fn [_ env ctx] {:keep (env/now)})}
-->

<!--action
{:id :guide/weekday
 :on [:cron {:minute 0 :hour 9 :weekday [:mon :tue :wed :thu :fri]}
      :tz "Europe/London"]
 :fn (fn [_ env ctx] {:keep (env/now)})}
-->

<!--action
{:id :guide/once
 :on [:at "2027-01-01T00:00:00+00:00[Europe/London]"]
 :fn (fn [_ env ctx] {:keep "Happy new year"})}
-->

<!--action
{:id :guide/live
 :on :open
 :fn (fn [_ env ctx]
       {:keep "this is saved"
        :show "this is only on your screen"})}
-->

<!--action
{:id :guide/address
 :on :open
 :fn (fn [] {:keep "12 *High* Street\nDublin"})}
-->

<!--action
{:id :guide/packing
 :on [:change "Packing.txt"]
 :needs {:read ["Packing.txt"]}
 :fn (fn [_ env ctx] {:keep (env/read "Packing.txt")})}
-->

<!--action
{:id :guide/budget
 :on [:change "Budget.table"]
 :needs {:read ["Budget.table"]}
 :fn (fn [_ env ctx]
       (let [rows (:rows (env/read "Budget.table"))]
         {:keep (str (env/format :currency (sum (map :amount rows)))
                     " in " (count rows) " rows")}))}
-->

<!--action
{:id :guide/place
 :on :open
 :fresh {:days 1}
 :needs {:fetch ["nominatim.openstreetmap.org"]}
 :fn (fn [{:keys [q]} env ctx]
       (let [r (first (env/fetch "https://nominatim.openstreetmap.org/search"
                                 {:q q :format "json" :limit 1}))]
         {:keep (str (:lat r) ", " (:lon r))}))}
-->

<!--action
{:id :guide/counter
 :on :tap
 :fn (fn [_ env ctx]
       {:keep (+ 1 (or (parse-number (or (:last ctx) "0")) 0))})}
-->

<!--action
{:id :guide/typo
 :on :open
 :fn (fn [] {:keep (cuont [1 2 3])})}
-->

<!--action
{:id :guide/hello
 :on :open
 :fn (fn [] {:keep 42})}
-->

# Actions: the complete guide

Everything an action can do in a Markdown document, with an example of each. A value with a tint is live: the action shown beside it makes it. Every result, message and error in the tables was produced by running it.

**It asks first** for section 7 (files) and section 8 (the web). Nothing else leaves this document.

**Contents**

1. The parts
2. Markers
3. An action's keys
4. When it runs
5. How long a value is good for
6. Kept or live
7. Files
8. The web
9. Time, formatting and the device
10. What a run knows
11. How a value looks
12. Every tag
13. Where a block goes
14. Table columns and cells
15. The language
16. When it goes wrong
17. When someone edits a value
18. Mistakes in writing
19. Permission
20. Limits
21. Other kinds of file
22. Adding to it later
23. What works where

## 1. The parts

A **value** is text an action keeps up to date. An **action** works it out. A **template** says how it looks, if it's more than text.

```markdown
There are <!--[kept guide/people]-->42<!--[kept/end]--> people coming.

<!--action
{:id :guide/people
 :on :open
 :fn (fn [] {:keep 42})}
-->
```

There are <!--[kept guide/people]-->0<!--[kept/end]--> people coming.

Everything is inside HTML comments, so other apps show only the sentence. Take `<!--` and `-->` off a marker and what's left is EDN, the data format Clojure uses.

## 2. Markers

### In a line: one each side

```markdown
There are <!--[kept guide/people]-->0<!--[kept/end]--> people.
```

There are <!--[kept guide/people]-->0<!--[kept/end]--> people.

### At the start of a line: one, after it

A comment can't come first on a line: Markdown would stop reading that line's formatting. So the closing marker names the action, and a dash stands for a value that hasn't run.

```markdown
—<!--[kept/end guide/people]--> **people** start this paragraph.

- —<!--[kept/end guide/people]--> start this bullet
- [ ] —<!--[kept/end guide/people]--> start this tick box

1. —<!--[kept/end guide/people]--> start this numbered item

> —<!--[kept/end guide/people]--> start this quote
```

—<!--[kept/end guide/people]--> **people** start this paragraph.

- —<!--[kept/end guide/people]--> start this bullet
- [ ] —<!--[kept/end guide/people]--> start this tick box

1. —<!--[kept/end guide/people]--> start this numbered item

> —<!--[kept/end guide/people]--> start this quote

A heading, a later line of a paragraph, an underlined title and the first cell of a table's row work the same way.

### On its own lines: one above, one below

```markdown
<!--[kept guide/list]-->
<!--[kept/end]-->
```

<!--[kept guide/list]-->
<!--[kept/end]-->

### Under a table: one for a whole column

See section 14.

### Several on a line

Only the first can start it.

```markdown
- —<!--[kept/end guide/people]--> people in <!--[kept guide/rooms]-->0<!--[kept/end]--> rooms
```

- —<!--[kept/end guide/people]--> people in <!--[kept guide/rooms]-->0<!--[kept/end]--> rooms

### With inputs

A map after the name is handed to the action, so one action serves many places.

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

### With settings

After the inputs come settings, each a keyword and a value.

| Setting | Says | Who writes it |
|---|---|---|
| `:as` | How it looks (section 11) | You |
| `:column`, `:row` | Which cells of the table above (section 14) | You |
| `:at` | When it last ran: `#inst "2026-11-29T19:30:00Z"` | Workspace |
| `:check` | Six letters made from a line-start value's words (section 17) | Workspace |
| Anything else | Kept as it's written (section 22) | A later version |

### Awkward characters

| To write | Write |
|---|---|
| `-->` or `<!--` in a marker's or an action's text | `--\u003e` and `\u003c!--`, inside a string |
| `\|` in the inputs of a marker in a table | `\u007c`, inside a string. Workspace changes it for you when it runs |
| `]` or `"` in a string | `"a ] b"` is fine, and `"say \"hi\""` |

### In code: never read

```markdown
Total: <!--[kept guide/people]-->not run<!--[kept/end]-->
```

And inline: `<!--[kept guide/people]-->not run<!--[kept/end]-->`.

## 3. An action's keys

| Key | Says | Left out |
|---|---|---|
| `:id` | Its name, a keyword. One of each in a document | It's an error |
| `:fn` | What it does | It's an error |
| `:on` | When it runs (section 4) | A tap runs it |
| `:fresh` | How long a value is good for (section 5) | Always runs |
| `:needs` | What it may reach (sections 7 to 9) | Nothing |
| `:as` | How its values look (section 11) | As text |
| `:v` | The version, `1` | `1` |
| Any other | Ignored, and kept | |

### The function

It takes up to three things: `request` (the marker's inputs), `env` (what it may ask for) and `ctx` (about this run). All four of these are good:

```clojure
(fn [] {:keep 1})
(fn [request] {:keep (:q request)})
(fn [request env] {:keep (env/now)})
(fn [request env ctx] {:keep (:trigger ctx)})
```

It can take its inputs apart as they arrive:

| Pattern | Gives |
|---|---|
| `[{:keys [q max]} env ctx]` | `q` and `max` by name |
| `[{:keys [q] :as all} env ctx]` | `q`, and the whole map as `all` |
| `[[a b] env ctx]` | The first two of a list |
| `[_ env ctx]` | Nothing: `_` means unused |

### Where it goes

Anywhere a comment can: usually at the end. In a list, indent it under an item:

- Book a taxi
  <!--action {:id :guide/indented :on :open :fn (fn [] {:keep "found, in a list"})} -->
- This list is still one list: <!--[kept guide/indented]-->not yet<!--[kept/end]-->

Section 18 says what happens elsewhere.

## 4. When it runs

### With the document

| `:on` | Runs |
|---|---|
| `:open` | Each time the document opens |
| `:tap` | When its value is tapped |
| `[:change "Packing.txt"]` | When that file changes, now or while the document was closed |
| `[:edit "isbn"]` | When that field changes. In a table file; not on iPhone yet |

Leaving `:on` out is a tap. A trigger a later version adds never runs here, and breaks nothing: `:on [:moon "full"]`.

```clojure
{:id :guide/opened
 :on :open
 :fn (fn [_ env ctx] {:keep (env/now)})}
```

Opened: <!--[kept guide/opened]-->not yet<!--[kept/end]-->

```clojure
{:id :guide/tapped
 :on :tap
 :fn (fn [_ env ctx] {:keep (str "tapped at " (env/now))})}
```

Tap this: <!--[kept guide/tapped]-->tap me<!--[kept/end]-->

```clojure
{:id :guide/untold
 :fn (fn [_ env ctx] {:keep (str "also a tap, at " (env/now))})}
```

And this: <!--[kept guide/untold]-->tap me too<!--[kept/end]-->

### On a clock, while the document is open

A cron string: minute, hour, day of the month, month, day of the week. In UTC unless it says otherwise.

| `:on` | Runs |
|---|---|
| `[:cron "* * * * *"]` | Every minute |
| `[:cron "0 9 * * 1-5"]` | 09:00 UTC, Monday to Friday |
| `[:cron "*/15 9-17 * * *"]` | Every quarter of an hour from 09:00 to 17:59 |
| `[:cron "0 9 1,15 * *"]` | 09:00 on the 1st and 15th |
| `[:cron "0 9 * * 1" :tz "Europe/Madrid"]` | 09:00 on Mondays in Madrid, through its clock changes |
| `[:cron "0 9 * * *" :tz :local]` | 09:00 wherever each person is |

Or a map of the same, with seconds and milliseconds too. What's left out is every one, or 0 for seconds and milliseconds.

| `:on` | Runs |
|---|---|
| `[:cron {:minute 0 :hour 9}]` | 09:00 every day |
| `[:cron {:minute 0 :hour 9 :weekday [:mon :wed :fri]}]` | 09:00 on three days |
| `[:cron {:minute "*/5"}]` | Every five minutes |
| `[:cron {:minute 30 :hour "9-17" :month [:jan :jul]}]` | Half past, in working hours, in two months |
| `[:cron {:minute 0 :hour 0 :day 1}]` | Midnight on the 1st |
| `[:cron {:second [0 30]}]` | Every half minute |
| `[:cron {:millisecond 500 :second 0}]` | Half a second past each minute |

| Map key | Values |
|---|---|
| `:millisecond` | 0 to 999 |
| `:second`, `:minute` | 0 to 59 |
| `:hour` | 0 to 23 |
| `:day` | 1 to 31 |
| `:month` | 1 to 12, or `:jan` to `:dec` |
| `:weekday` | `:mon` to `:sun`, or 0 to 6 with Sunday as 0 |

With both `:day` and `:weekday`, either one is enough, as in cron. A time the clocks skip moves forward by the gap, and one that happens twice runs once. Workspace looks once a minute, so anything finer than that isn't exact.

```clojure
{:id :guide/minute
 :on [:cron "* * * * *"]
 :fn (fn [_ env ctx] {:keep (env/now)})}
```

Every minute: <!--[kept guide/minute]-->not yet<!--[kept/end]-->

### Once

| `:on` | Runs |
|---|---|
| `[:at "2027-01-01T00:00:00+00:00[Europe/London]"]` | At that moment. The named zone must agree with the offset |
| `[:at "2027-01-01T00:00:00Z"]` | The same, in UTC |

```clojure
{:id :guide/once
 :on [:at "2027-01-01T00:00:00+00:00[Europe/London]"]
 :fn (fn [] {:keep "Happy new year"})}
```

At midnight on 1 January 2027: <!--[kept guide/once]-->not yet<!--[kept/end]-->

### Written wrongly

| `:on` | What it says |
|---|---|
| `[:cron "* * *"]` | "* * *" isn't a five-field cron string, like "0 9 * * 1-5" |
| `[:cron {:minuet 5}]` | :minuet isn't a cron key; the keys are :millisecond :second :minute :hour :day :month :weekday |
| `[:cron {:minute 75}]` | :minute 75 is outside 0–59 |
| `[:cron "0 9 * * *" :tz "Europe/Atlantis"]` | "Europe/Atlantis" isn't an IANA time zone, like "Europe/Madrid" |
| `[:at "tomorrow"]` | "tomorrow" isn't a moment; write it as RFC 9557 does, like "2026-11-26T09:00:00+01:00[Europe/Madrid]" |
| `[:at "2027-07-01T00:00:00+00:00[Europe/London]"]` | "2027-07-01T00:00:00+00:00[Europe/London]" isn't a moment; write it as RFC 9557 does, like "2026-11-26T09:00:00+01:00[Europe/Madrid]": datetime could not resolve to a timestamp since `reject` conflict resolution was chosen, and because datetime has offset `+00`, but the time zone `Europe/London` for the given datetime unambiguously has offset `+01` |
| `[:change]` | [:change] isn't written right; see the reference's Triggers |

### Once for everyone

Devices that share a document don't each run a clock's action. Before a run, a device looks at the time in the marker, and a run that already covered this moment isn't repeated. It's an aim, not a promise: two devices can start before either sees the other.

## 5. How long a value is good for

`:fresh` holds an action back while its value is newer than that.

| Write | Means |
|---|---|
| `:fresh {:seconds 30}` | 30 seconds |
| `:fresh {:minutes 2}` | 2 minutes |
| `:fresh {:hours 6}` | 6 hours |
| `:fresh {:days 1}` | 1 day |
| `:fresh {:weeks 1}` | 1 week |
| `:fresh {:months 1}` | 1 month |
| `:fresh {:years 1}` | 1 year |
| `:fresh {:days 1 :hours 12}` | 1 day 12 hours |

| Wrong | What it says |
|---|---|
| `:fresh "PT2M"` | :fresh is a map, like {:minutes 2} |
| `:fresh {:minute 2}` | :fresh counts :seconds, :minutes, :hours, :days, :weeks, :months or :years |
| `:fresh {:hours 1.5}` | :hours is a whole number |
| `:fresh {:hours -1}` | :hours is a whole number |
| `:fresh {}` | :fresh counts :seconds, :minutes, :hours, :days, :weeks, :months or :years |

It counts for opening, taps and file changes as well as clocks. New inputs in a table file run it anyway.

```clojure
{:id :guide/fresh
 :on :open
 :fresh {:minutes 2}
 :fn (fn [_ env ctx] {:keep (env/now)})}
```

At most every two minutes: <!--[kept guide/fresh]-->not yet<!--[kept/end]-->

## 6. Kept or live

| Result | Means |
|---|---|
| `{:keep x}` | Saved in the document, for everyone |
| `{:show x}` | Drawn on this device only, never saved |
| `{:keep x :show y}` | Saves one, draws the other |

```clojure
{:id :guide/both
 :on :open
 :fn (fn [] {:keep "this is saved"
             :show "only your screen says this"})}
```

Both: <!--[kept guide/both]-->not yet<!--[kept/end]-->

### What can be kept

Without a template, a value is written as text:

| Write | Gives |
|---|---|
| `"plain"` | `plain` |
| `42` | `42` |
| `4.5` | `4.5` |
| `true` | `true` |
| `nil` | nothing |
| `["a" "b" "c"]` | `a, b, c` |
| `[53.3 -6.2]` | `53.3, -6.2` |
| `[]` | nothing |
| `{:a 1}` | `{:a 1}` |
| `:word` | `:word` |
| `[["a" 1] ["b" 2]]` | `[["a" 1] ["b" 2]]` |

The last three have no text of their own, so they show as data. Give them a template.

### It's only ever text

Line breaks are kept. Markdown in a value shows as it was typed.

```clojure
{:id :guide/address
 :on :open
 :fn (fn [] {:keep "12 *High* Street\nDublin\n# not a heading"})}
```

—<!--[kept/end guide/address]-->

In a heading, or a table's cell, a line break is a space.

### Wrong

| The function gives | What it says |
|---|---|
| `1` | an action returns a map with :keep or :show |
| `{}` | an action returns a map with :keep or :show |
| `{:kept 1}` | an action returns :keep and :show, not :kept |
| `nil` | an action returns a map with :keep or :show |

## 7. Files

Name each file in `:needs`. A path is relative to this document and stays inside the workspace, or this document's folder. It asks first.

```clojure
{:id :guide/packing
 :on [:change "Packing.txt"]
 :needs {:read ["Packing.txt"]}
 :fn (fn [_ env ctx] {:keep (env/read "Packing.txt")})}
```

Packing: <!--[kept guide/packing]-->not read yet<!--[kept/end]-->

```clojure
{:id :guide/budget
 :on [:change "Budget.table"]
 :needs {:read ["Budget.table"]}
 :as [:span [:strong total] " in " [:em n " rows"]]
 :fn (fn [_ env ctx]
       (let [rows (:rows (env/read "Budget.table"))]
         {:keep {:total (env/format :currency (sum (map :amount rows)))
                 :n (count rows)}}))}
```

Budget: <!--[kept guide/budget]-->not read yet<!--[kept/end]-->

| File | Arrives as |
|---|---|
| Markdown, plain text | Its text |
| JSON, JSON Canvas | Its data |
| `.table` | `{:fields [...] :rows [...] :tables {...}}`, the first table's rows |

A name that's a good keyword is one: `(:amount row)`. Any other stays text: `(get row "unit price")`.

| Wrong | What it says |
|---|---|
| `:needs {}`, then `(env/read "a.txt")` | the action doesn't declare reading a.txt; add it to :needs :read |
| `:needs {:read ["a.txt"]}`, then `(env/read "b.txt")` | the action doesn't declare reading b.txt; add it to :needs :read |
| `:needs {:read ["../a.txt"]}` | "../a.txt" isn't a path inside the workspace |
| `:needs {:read ["/etc/hosts"]}` | "/etc/hosts" isn't a path inside the workspace |
| `:needs {:read "a.txt"}` | :needs :read is a list of strings |

## 8. The web

Name each site in `:needs`. It asks first.

```clojure
{:id :guide/place
 :on :open
 :fresh {:days 1}
 :needs {:fetch ["nominatim.openstreetmap.org"]}
 :as {:default [:span lat ", " lon]
      :link    [:a {:href map} name]}
 :fn (fn [{:keys [q]} env ctx]
       (let [r (first (env/fetch "https://nominatim.openstreetmap.org/search"
                                 {:q q :format "json" :limit 1}))]
         {:keep {:name q :lat (:lat r) :lon (:lon r)
                 :map (str "https://www.openstreetmap.org/?mlat=" (:lat r) "&mlon=" (:lon r))}}))}
```

Dublin is at <!--[kept guide/place {:q "Dublin"}]-->not looked up yet<!--[kept/end]-->.

We meet in <!--[kept guide/place {:q "Lisbon"} :as :link]-->not looked up yet<!--[kept/end]-->.

### Reading

```clojure
(env/fetch "https://api.example.org/items")
(env/fetch "https://api.example.org/items" {:q "dune" :limit 5})
(env/fetch "https://api.example.org/items" nil {:headers {"x-trace" "abc"}})
```

### Sending

It needs the method too, so a site an action may read can't be changed by it.

```clojure
:needs {:fetch ["api.example.org" [:post "api.example.org"]]}

(env/fetch "https://api.example.org/items" nil
           {:method :post :body {:title "Dune"}})
```

Methods: `:get`, `:head`, `:post`, `:put`, `:patch`, `:delete`. A body that's text is sent as text, and anything else as JSON. I didn't send anything in making this guide.

### What comes back

| Answer | The action gets |
|---|---|
| 200 to 299 | Its JSON as data, or its text, or `nil` when empty |
| Any other number | The run fails: `:error` |
| No connection | `:offline` |
| Too slow (10 seconds) | `:timeout` |
| A certificate that can't be trusted | `:error`, and nothing is sent |
| Over 5 MB | `:error` |

A read follows up to 5 redirects, to sites it may read. A send follows none. One site is asked 5 times at once, then once a second.

| Wrong | What it says |
|---|---|
| `(env/fetch "http://example.org/")` | "http://example.org/" isn't an https:// address |
| `(env/fetch "https://example.com/")` | the action doesn't declare fetching from example.com; add "example.com" to :needs :fetch |
| `(env/fetch "https://example.org/" nil {:method :post})` | the action doesn't declare sending to example.org with POST; add [:post "example.org"] to :needs :fetch |
| `(env/fetch "https://example.org/" nil {:headers {"cookie" "a"}})` | an action can't set the cookie header: that's the app's to send |
| `:needs {:fetch ["https://example.org/x"]}` | "https://example.org/x" isn't a site's name alone, like "api.example.org" |
| `:needs {:fetch [[:steal "example.org"]]}` | :needs :fetch is a list of hosts, each "host" to read from it or [:post "host"] to send to it |

## 9. Time, formatting and the device

Currency, numbers and dates follow the device. These are British.

| Write | Gives |
|---|---|
| `(env/now)` | `2026-11-29T19:30:00.000Z` |
| `(env/format :currency 12.5)` | `£12.50` |
| `(env/format :number 1234567.891)` | `1,234,567.891` |
| `(env/format :date "2026-12-01")` | `1 Dec 2026` |

| Write | What it says |
|---|---|
| `(env/format :currency "ten")` | can't format "ten" as currency |
| `(env/format :date "soon")` | can't format "soon" as date |
| `(env/format :colour 1)` | can't format 1 as colour |
| `(env/nwo)` | env/nwo isn't something an action can ask for (suggests env/now) |

| Ask | Needs | Today |
|---|---|---|
| `(env/locate)` | `:needs {:locate true}` | Always denied: no app answers it yet |
| `(env/ask "Which?" ["red" "green"])` | `:needs {:ask true}` | Always denied |
| `(env/write path text)` | `:needs {:write [...]}` | Proposed, not built |
| `(env/conn name)` | `:needs {:conn [...]}` | Later |

## 10. What a run knows

| In `ctx` | Holds |
|---|---|
| `:trigger` | What ran it: `:open`, `:tap`, `:clock`, `[:change "a.txt"]` |
| `:action` | Its name |
| `:place` | Which value: `"m:0"` is the first in the document |
| `:last`, `:last-at` | The value there now, as text, and when. Neither before its first run |
| `:slot` | The moment a clock's run is for |
| `:locale` | The device's language and region |

```clojure
{:id :guide/ctx
 :on :open
 :fn (fn [_ env ctx]
       {:keep (str (:trigger ctx) " " (:action ctx) " " (:place ctx) " " (:locale ctx))})}
```

This run: <!--[kept guide/ctx]-->not yet<!--[kept/end]-->

A counter, from its own last value:

```clojure
{:id :guide/counter
 :on :tap
 :fn (fn [_ env ctx]
       {:keep (+ 1 (or (parse-number (or (:last ctx) "0")) 0))})}
```

Taps: <!--[kept guide/counter]-->0<!--[kept/end]-->

`:last` is what's in the document, so with a template it has that template's words and marks.

## 11. How a value looks

A template is EDN. It's evaluated with the value, and gives Hiccup: `[:tag {settings} contents]`.

### Where it can be

The marker's wins, then the action's, then plain text.

```clojure
{:id :guide/hotel
 :on :open
 :as {:default [:a {:href web} name]
      :price   [:strong price]}
 :fn (fn [] {:keep {:name "The Harbour" :web "https://example.org/harbour"
                    :price "€420" :rooms 3}})}
```

| Marker | Shows |
|---|---|
| `[kept guide/hotel]` | The action's `:default` |
| `[kept guide/hotel :as :price]` | The action's `:price` |
| `[kept guide/hotel :as [:em rooms " rooms"]]` | Its own |

- Default: <!--[kept guide/hotel]-->0<!--[kept/end]-->
- Named: <!--[kept guide/hotel :as :price]-->0<!--[kept/end]-->
- Its own: <!--[kept guide/hotel :as [:em rooms " rooms"]]-->0<!--[kept/end]-->

An action's `:as` can also be one template, for every value it fills.

### What it can use

| Name | Is |
|---|---|
| `value` | What the action kept |
| `price`, `rooms` | When that's a map, each of its names |
| The language (section 15) | All of it, with `for`, but nothing from `env` |

| Template | Given | Writes |
|---|---|---|
| `[:strong value]` | `42` | `**42**` |
| `[:span a " and " b]` | `{:a 1 :b 2}` | `1 and 2` |
| `(if (< value 5) [:strong "nearly full"] "plenty")` | `3` | `**nearly full**` |
| `(when (> value 5) "a lot")` | `3` | nothing |
| `[:span (for [x value] [:code x])]` | `["a" "b"]` | ``` `a``b` ``` |
| `[:ul (map :name value)]` | `[{:name "Ann"} {:name "Bo"}]` | `Ann, Bo` |
| `[:span "a" nil false "b"]` | `nil` | `ab` |
| `(str value "!")` | `"hi"` | `hi!` |
| `(or (:nick value) (:name value))` | `{:name "Ann"}` | `Ann` |
| `(let [n (count value)] [:span n " in all"])` | `[1 2 3]` | `3 in all` |

`nil` and `false` show nothing, and a list of contents is opened up.

### Data is only ever text

| Template | Given | Writes |
|---|---|---|
| `[:strong value]` | `"*a*"` | `**\*a\***` |
| `[:em value]` | `"[a](b)"` | `*\[a\](b)*` |
| `[:span value]` | `"<b>"` | `&lt;b>` |
| `[:span value]` | `"a & b"` | `a &amp; b` |
| `[:code value]` | ``"a`b"`` | ``` ``a`b`` ``` |
| `[:span value]` | `"2026-11-29"` | `2026-11-29` |
| `[:span value]` | `"snake_case"` | `snake_case` |

On GitHub, `$x$`, `:+1:` and `@name` in data still become math, an emoji and a mention. It has no way to prevent that.

### Wrong

| Template | Given | What it says |
|---|---|---|
| `[:stong value]` | `1` | there is no :stong. Did you mean :strong? |
| `[:strong vallue]` | `1` | vallue isn't defined. Did you mean value? |
| `(env/now)` | `1` | a template can't ask for anything; the action does that |
| `(env/read "a")` | `1` | a template can't ask for anything; the action does that |
| `[:math value]` | `"x"` | :math isn't supported yet |
| `[:footnote value]` | `"x"` | :footnote isn't supported yet |
| `[:embed value]` | `"x"` | :embed isn't supported yet |
| `[:table [:tr [:td value]]]` | `1` | :table needs lines of its own |
| `:missing` | `1` | a/b has no look called :missing |
| `[:a {:href value} "x"]` | `"javascript:alert(1)"` | "javascript:alert(1)" isn't a web address, an email address or a file |
| `[:a {:href value} "x"]` | `"//example.org"` | "//example.org" isn't a web address, an email address or a file |
| `[:a "x"]` | `1` | :a needs {:href address} |
| `[:img {}]` | `1` | :img needs {:src file} |
| `(reduce + (range 100000000))` | `1` | the action made a value larger than this device allows (4194304 bytes) |
| `(fn [x] x)` | `1` | a function can't be kept in data |

The value stays as it was, faded.

## 12. Every tag

### Within a line

| Template | Given | Writes |
|---|---|---|
| `[:strong value]` | `42` | `**42**` |
| `[:em value]` | `42` | `*42*` |
| `[:strong [:em value]]` | `42` | `***42***` |
| `[:del value]` | `42` | `~~42~~` |
| `[:span "H" [:sub 2] "O"]` | `nil` | `H<sub>2</sub>O` |
| `[:span "x" [:sup value]]` | `2` | `x<sup>2</sup>` |
| `[:ins value]` | `42` | `<ins>42</ins>` |
| `[:code value]` | `"let a"` | `` `let a` `` |
| `[:a {:href "https://example.org"} value]` | `"Rome"` | `[Rome](https://example.org)` |
| `[:a {:href "Other file.md#top"} value]` | `"file"` | `[file](Other%20file.md#top)` |
| `[:a {:href "mailto:a@example.org"} value]` | `"post"` | `[post](mailto:a@example.org)` |
| `[:a {:href value} [:strong "x"]]` | `"a)(b"` | `[**x**](a%29%28b)` |
| `[:img {:src "map.png" :alt "A map"}]` | `nil` | `![A map](map.png)` |
| `[:span "a" [:br] "b"]` | `nil` | `a\ ⏎ b` |

Where Markdown's marks wouldn't be read, HTML's tags are written, and spaces move outside:

| Template | Given | Writes |
|---|---|---|
| `[:span "a" [:strong "b"] "c"]` | `nil` | `a**b**c` |
| `[:span "a" [:strong "(b)"] "c"]` | `nil` | `a<strong>(b)</strong>c` |
| `[:span "a" [:em " b "] "c"]` | `nil` | `a *b* c` |
| `[:span [:strong "a"] [:em "b"]]` | `nil` | `<strong>a</strong><em>b</em>` |
| `[:strong ""]` | `nil` | nothing |

- Bold: <!--[kept guide/people :as [:strong value]]-->0<!--[kept/end]-->
- Italic: <!--[kept guide/people :as [:em value]]-->0<!--[kept/end]-->
- Both: <!--[kept guide/people :as [:strong [:em value]]]-->0<!--[kept/end]-->
- Struck through: <!--[kept guide/people :as [:del value]]-->0<!--[kept/end]-->
- Sub and superscript: <!--[kept guide/people :as [:span "H" [:sub 2] "O, x" [:sup value]]]-->0<!--[kept/end]-->
- Underline: <!--[kept guide/people :as [:ins value]]-->0<!--[kept/end]-->
- Code: <!--[kept guide/people :as [:code value]]-->0<!--[kept/end]-->
- Link: <!--[kept guide/people :as [:a {:href "https://example.org"} value " people"]]-->0<!--[kept/end]-->
- A line break: <!--[kept guide/people :as [:span value [:br] "people"]]-->0<!--[kept/end]-->

### On its own lines

**A heading, `:h1` to `:h6`**

```clojure
[:h4 "Packing for " value]
```

<!--[kept guide/people :as [:h4 "Packing for " value]]-->
<!--[kept/end]-->

**A paragraph**

```clojure
[:p "There are " [:strong value] " people."]
```

<!--[kept guide/people :as [:p "There are " [:strong value] " people."]]-->
<!--[kept/end]-->

**Bullets**

```clojure
[:ul [:li "a"] [:li "b"]]
```

<!--[kept guide/people :as [:ul [:li "a"] [:li "b"]]]-->
<!--[kept/end]-->

**Bullets, without `:li`**

```clojure
[:ul ["a" "b"]]
```

<!--[kept guide/people :as [:ul ["a" "b"]]]-->
<!--[kept/end]-->

**Numbers**

```clojure
[:ol ["a" "b"]]
```

<!--[kept guide/people :as [:ol ["a" "b"]]]-->
<!--[kept/end]-->

**Numbers from 3**

```clojure
[:ol {:start 3} ["a" "b"]]
```

<!--[kept guide/people :as [:ol {:start 3} ["a" "b"]]]-->
<!--[kept/end]-->

**A list in a list**

```clojure
[:ul [:li "a" [:ol ["one" "two"]]] [:li "b"]]
```

<!--[kept guide/people :as [:ul [:li "a" [:ol ["one" "two"]]] [:li "b"]]]-->
<!--[kept/end]-->

**Tick boxes**

```clojure
[:ul [:li {:checked true} "done"] [:li {:checked false} "to do"]]
```

<!--[kept guide/people :as [:ul [:li {:checked true} "done"] [:li {:checked false} "to do"]]]-->
<!--[kept/end]-->

**A quote**

```clojure
[:blockquote "Bring a coat." [:br] "Really."]
```

<!--[kept guide/people :as [:blockquote "Bring a coat." [:br] "Really."]]-->
<!--[kept/end]-->

**A quote with a list in it**

```clojure
[:blockquote [:p "Take:"] [:ul ["a" "b"]]]
```

<!--[kept guide/people :as [:blockquote [:p "Take:"] [:ul ["a" "b"]]]]-->
<!--[kept/end]-->

**An alert: note**

```clojure
[:blockquote {:alert :note} "This is a note."]
```

<!--[kept guide/people :as [:blockquote {:alert :note} "This is a note."]]-->
<!--[kept/end]-->

**An alert: tip**

```clojure
[:blockquote {:alert :tip} "This is a tip."]
```

<!--[kept guide/people :as [:blockquote {:alert :tip} "This is a tip."]]-->
<!--[kept/end]-->

**An alert: important**

```clojure
[:blockquote {:alert :important} "This is a important."]
```

<!--[kept guide/people :as [:blockquote {:alert :important} "This is a important."]]-->
<!--[kept/end]-->

**An alert: warning**

```clojure
[:blockquote {:alert :warning} "This is a warning."]
```

<!--[kept guide/people :as [:blockquote {:alert :warning} "This is a warning."]]-->
<!--[kept/end]-->

**An alert: caution**

```clojure
[:blockquote {:alert :caution} "This is a caution."]
```

<!--[kept guide/people :as [:blockquote {:alert :caution} "This is a caution."]]-->
<!--[kept/end]-->

**Code**

```clojure
[:pre "plain"]
```

<!--[kept guide/people :as [:pre "plain"]]-->
<!--[kept/end]-->

**Code in a language**

```clojure
[:pre {:lang "js"} "let a = 1"]
```

<!--[kept guide/people :as [:pre {:lang "js"} "let a = 1"]]-->
<!--[kept/end]-->

**A diagram**

```clojure
[:pre {:lang "mermaid"} "graph TD; A---B"]
```

<!--[kept guide/people :as [:pre {:lang "mermaid"} "graph TD; A---B"]]-->
<!--[kept/end]-->

**A table**

```clojure
[:table [:tr [:th "City"] [:th "Nights"]] [:tr [:td "Rome"] [:td 2]]]
```

<!--[kept guide/people :as [:table [:tr [:th "City"] [:th "Nights"]] [:tr [:td "Rome"] [:td 2]]]]-->
<!--[kept/end]-->

**A table, aligned**

```clojure
[:table [:tr [:th {:align :left} "L"] [:th {:align :center} "C"] [:th {:align :right} "R"]] [:tr [:td 1] [:td 2] [:td 3]]]
```

<!--[kept guide/people :as [:table [:tr [:th {:align :left} "L"] [:th {:align :center} "C"] [:th {:align :right} "R"]] [:tr [:td 1] [:td 2] [:td 3]]]]-->
<!--[kept/end]-->

**A collapsed section**

```clojure
[:details [:summary "More"] [:p "Hidden until opened."]]
```

<!--[kept guide/people :as [:details [:summary "More"] [:p "Hidden until opened."]]]-->
<!--[kept/end]-->

**An open one**

```clojure
[:details {:open true} [:summary "Less"] [:ul ["a" "b"]]]
```

<!--[kept guide/people :as [:details {:open true} [:summary "Less"] [:ul ["a" "b"]]]]-->
<!--[kept/end]-->

**A divider**

```clojure
[:hr]
```

<!--[kept guide/people :as [:hr]]-->
<!--[kept/end]-->

**Several blocks**

```clojure
[:div [:h4 "Title"] [:p "Text."] [:ul ["a" "b"]]]
```

<!--[kept guide/people :as [:div [:h4 "Title"] [:p "Text."] [:ul ["a" "b"]]]]-->
<!--[kept/end]-->

**Two bare pieces of text are one paragraph**

```clojure
[:div "one " [:strong "two"] [:hr] "three"]
```

<!--[kept guide/people :as [:div "one " [:strong "two"] [:hr] "three"]]-->
<!--[kept/end]-->

**A table's cell with a bar and a break**

```clojure
[:table [:tr [:th "a|b"]] [:tr [:td "c" [:br] "d"]]]
```

<!--[kept guide/people :as [:table [:tr [:th "a|b"]] [:tr [:td "c" [:br] "d"]]]]-->
<!--[kept/end]-->

**Code that has a fence in it**

```clojure
[:pre "before\n```\nafter"]
```

<!--[kept guide/people :as [:pre "before\n```\nafter"]]-->
<!--[kept/end]-->

**Several items in an item**

```clojure
[:ul [:li [:p "a"] [:p "b"]] [:li "c"]]
```

<!--[kept guide/people :as [:ul [:li [:p "a"] [:p "b"]] [:li "c"]]]-->
<!--[kept/end]-->

Tick boxes made this way are redrawn by the next run, so a tick you make doesn't last.

### Reserved

`:math`, `:footnote` and `:embed` are names kept for later. Today they fail.

## 13. Where a block goes

What follows the value in its paragraph decides.

| The place | A list | Any other block |
|---|---|---|
| On its own lines | Written there | Written there |
| Ends its paragraph | Below it | Below it |
| Ends a list's item | Below it, indented | Below it, indented, with a blank line |
| Text follows it | Commas | Fails, and stays as it was |
| Heading, table cell, quote | Commas | Fails, and stays as it was |

**On its own lines**

<!--[kept guide/list]-->
<!--[kept/end]-->

**Ends its paragraph**

Packing list: <!--[kept guide/list]-->0<!--[kept/end]-->

**Ends an item**

- Bag: <!--[kept guide/list]-->0<!--[kept/end]-->
- Book a taxi

**Text follows it**

Take <!--[kept guide/list]-->0<!--[kept/end]--> to Rome.

**Alone, as a dash**

—<!--[kept/end guide/list]-->

**In a quote**

> Take <!--[kept guide/list]-->0<!--[kept/end]-->

**In a table's cell**

| What |
|---|
| Take <!--[kept guide/list]-->0<!--[kept/end]--> |

**A table where there's no room:** it stays as it was, <!--[kept guide/people :as [:table [:tr [:th value]]]]-->unchanged<!--[kept/end]-->, and is faded.

## 14. Table columns and cells

One marker under the table. The cells hold nothing but their text.

### A column

The action runs once for each row, and its inputs are the rest of the row.

```markdown
<!--[kept guide/stay :column "Cost" :as [:strong value]]-->
```

```clojure
{:id :guide/stay
 :on :open
 :fn (fn [{:keys [Nights]} env ctx]
       {:keep (env/format :currency (* 42 (parse-number Nights)))})}
```

| City   | Nights | Cost |
|--------|-------:|-----:|
| Dublin | 3      |      |
| Rome   | 2      |      |

<!--[kept guide/stay :column "Cost" :as [:strong value]]-->

### One cell

The row whose first cell says so.

| What  | Amount |
|-------|--------|
| Food  | 120    |
| Total |        |

<!--[kept guide/people :column "Amount" :row "Total"]-->

### With inputs of its own

They're added to the row's, and win.

| City  | Rate |
|-------|------|
| Cork  |      |

<!--[kept guide/rate {:rate 9} :column "Rate"]-->

A column's name that isn't a good keyword arrives as text: `(get request "Unit price")`. Every cell arrives as text.

### A value inside a cell

Works too. It has no tint, and can't be tapped, on iPhone yet.

| Guests | Where |
|--------|-------|
| —<!--[kept/end guide/people]--> | Dublin |
| About <!--[kept guide/people]-->0<!--[kept/end]--> | Rome |

### When something changes

| Change | What happens |
|---|---|
| A row is added | It's filled on the next run |
| Rows are sorted or removed | Nothing: each cell goes with its row |
| A row changes while the action runs | That row waits for the next run |
| Someone types in a filled cell | The next run replaces it |
| The column or row is renamed | It stops, and the text stays |

| Written | What happens |
|---|---|
| `\| A \| ⏎ \|-\| ⏎ \| 1 \| ⏎  ⏎ <!--[kept a/b :column "B"]-->` | there's no column called "B". Did you mean "A"? |
| `\| Cost \| ⏎ \|-\| ⏎ \| 1 \| ⏎  ⏎ <!--[kept a/b :column "Cots"]-->` | there's no column called "Cots". Did you mean "Cost"? |
| `\| A \| ⏎ \|-\| ⏎ \| 1 \| ⏎  ⏎ <!--[kept a/b :column "A" :row "x"]-->` | there's no row called "x" |
| `Text ⏎  ⏎ <!--[kept a/b :column "A"]-->` | there's no table above the marker for column "A" |
| `\| A \| ⏎ \|-\| ⏎ \| 1 \| ⏎  ⏎ <!--[kept a/b :column A]-->` | :column is text, like "Guests" |

## 15. The language

A small part of Clojure, without anything that changes a value or outlives a run.

### Deciding and naming

| Write | Gives |
|---|---|
| `(if true "yes" "no")` | `yes` |
| `(if false "yes")` | nothing |
| `(when true "yes")` | `yes` |
| `(when nil "yes")` | nothing |
| `(do 1 2)` | `2` |
| `(and 1 2)` | `2` |
| `(and nil 2)` | nothing |
| `(or nil 2)` | `2` |
| `(or false nil)` | nothing |
| `(let [a 2 b (+ a 1)] (* a b))` | `6` |
| `(let [{:keys [x y]} {:x 1 :y 2}] (+ x y))` | `3` |
| `(let [[a b] [1 2]] (+ a b))` | `3` |
| `((fn [x] (+ x 1)) 4)` | `5` |
| `(for [x [1 2 3]] (* x x))` | `1, 4, 9` |
| `(for [[k v] [["a" 1] ["b" 2]]] (str k v))` | `a1, b2` |

Only `nil` and `false` are no. `0`, `""` and `[]` are yes: `(if 0 "yes" "no")` gives `yes`.

### Comparing

| Write | Gives |
|---|---|
| `(= 1 1)` | `true` |
| `(= 1 1.0)` | `false` |
| `(= [1 2] [1 2])` | `true` |
| `(= "a" "a" "a")` | `true` |
| `(not= 1 2)` | `true` |
| `(< 1 2 3)` | `true` |
| `(> 3 2)` | `true` |
| `(<= 2 2)` | `true` |
| `(>= 1 2)` | `false` |
| `(not nil)` | `true` |
| `(nil? nil)` | `true` |
| `(empty? [])` | `true` |
| `(empty? "")` | `true` |
| `(empty? nil)` | `true` |
| `(string? "a")` | `true` |
| `(number? 1.5)` | `true` |
| `(map? {})` | `true` |
| `(vector? [])` | `true` |

### Numbers

| Write | Gives |
|---|---|
| `(+ 1 2 3)` | `6` |
| `(+)` | `0` |
| `(- 10 4 1)` | `5` |
| `(- 5)` | `-5` |
| `(* 2 3 4)` | `24` |
| `(/ 9 2)` | `4.5` |
| `(/ 6 3)` | `2` |
| `(/ 2)` | `0.5` |
| `(+ 0.1 0.2)` | `0.30000000000000004` |
| `(sum [1 2 3])` | `6` |
| `(sum [])` | `0` |
| `(min 4 2 9)` | `2` |
| `(max 4 2 9)` | `9` |
| `(round 3.5)` | `4` |
| `(round -3.5)` | `-4` |
| `(round 3.14159 2)` | `3.14` |
| `(parse-number "42")` | `42` |
| `(parse-number "4.5")` | `4.5` |
| `(parse-number "many")` | nothing |
| `9007199254740993` | `9007199254740993` |

### Lists

| Write | Gives |
|---|---|
| `(vector 1 2)` | `1, 2` |
| `(count [1 2 3])` | `3` |
| `(count "abc")` | `3` |
| `(count {:a 1})` | `1` |
| `(count nil)` | `0` |
| `(first [1 2])` | `1` |
| `(first [])` | nothing |
| `(second [1 2])` | `2` |
| `(last [1 2])` | `2` |
| `(rest [1 2 3])` | `2, 3` |
| `(rest [])` | nothing |
| `(nth [1 2 3] 1)` | `2` |
| `(nth [1] 9)` | nothing |
| `(concat [1] [2] [3])` | `1, 2, 3` |
| `(range 4)` | `0, 1, 2, 3` |
| `(map (fn [n] (* n 2)) [1 2])` | `2, 4` |
| `(map :name [{:name "a"} {:name "b"}])` | `a, b` |
| `(filter (fn [n] (> n 1)) [1 2 3])` | `2, 3` |
| `(reduce + [1 2 3])` | `6` |
| `(reduce + 10 [1 2 3])` | `16` |
| `(reduce (fn [a b] (str a b)) "" ["x" "y"])` | `xy` |

### Maps and sets

| Write | Gives |
|---|---|
| `(hash-map :a 1)` | `{:a 1}` |
| `{:a 1 :b 2}` | `{:a 1 :b 2}` |
| `(:a {:a 1})` | `1` |
| `(:z {:a 1})` | nothing |
| `(:z {:a 1} "none")` | `none` |
| `(get {:a 1} :a)` | `1` |
| `(get {:a 1} :z 0)` | `0` |
| `(get {"unit price" 3} "unit price")` | `3` |
| `(get-in {:a {:b 2}} [:a :b])` | `2` |
| `(assoc {:a 1} :b 2)` | `{:a 1 :b 2}` |
| `(assoc nil :a 1)` | `{:a 1}` |
| `(contains? {:a 1} :a)` | `true` |
| `(contains? #{1 2} 2)` | `true` |
| `(keys {:a 1 :b 2})` | `[:a :b]` |
| `(vals {:a 1 :b 2})` | `1, 2` |
| `#{1 2}` | `#{1 2}` |

### Text

| Write | Gives |
|---|---|
| `(str "Total: " 42)` | `Total: 42` |
| `(str "a" nil "b")` | `ab` |
| `(str :word)` | `:word` |
| `(str [1 2])` | `[1 2]` |
| `(str)` | nothing |
| `"line one\nline two"` | `line one ⏎ line two` |
| `"a \"quoted\" word"` | `a "quoted" word` |

Splitting, joining, trimming, replacing, upper and lower case, and patterns aren't here yet (#115, #116).

### Wrong

| Write | What it says |
|---|---|
| `(cuont [1 2])` | cuont isn't defined (suggests count) |
| `(+ 1 "a")` | "a" isn't a number |
| `(/ 1 0)` | division by zero |
| `(nth [1 2] "a")` | nth can't take [1 2] "a" |
| `(map 1 [1 2])` | 1 isn't a function |
| `(1 2)` | 1 isn't a function |
| `(range -1)` | range can't take -1 |
| `(first 5)` | 5 isn't a list |
| `(let [a] a)` | let's bindings come in pairs |
| `(if)` | if takes a test, a then and an optional else |
| `(fn [a] a)` | a function can't be kept in data |
| `((fn [a] a))` | a function of 1 argument(s) was given 0 |
| `(get-in {:a 1} :a)` | get-in can't take {:a 1} :a |
| `unknown` | unknown isn't defined |
| `(min)` | min can't take  |
| `(keys [1])` | keys can't take [1] |
| `(for [x] x)` | for takes one [name list] |
| `#inst "2026-01-01T00:00:00Z"` | #inst values can't be used in an action |
| `(env/fetch)` | env/fetch was given the wrong arguments |

## 16. When it goes wrong

The value stays as it was, faded, and a tap says since when.

| Reason | Means |
|---|---|
| `:offline` | No connection |
| `:timeout` | A request, or the whole run, took too long. A run has 10 seconds on iPhone |
| `:denied` | The person, the app or the network said no |
| `:refused` | It asked for something not in `:needs`, or not allowed here |
| `:limit` | It nested too deep, or made something too large |
| `:error` | A request failed |
| `:failed` | A mistake in the action or its template |

Each of these fails on purpose:

```clojure
{:id :guide/typo
 :on :open
 :fn (fn [_ env ctx] {:keep (cuont [1 2 3])})}
```

A misspelt function: <!--[kept guide/typo]-->stays like this<!--[kept/end]-->

```clojure
{:id :guide/sum
 :on :open
 :fn (fn [_ env ctx] {:keep (+ 1 "a")})}
```

Text in a sum: <!--[kept guide/sum]-->stays like this<!--[kept/end]-->

```clojure
{:id :guide/spin
 :on :open
 :fn (fn [_ env ctx] {:keep (reduce + (range 100000000))})}
```

Too much work: <!--[kept guide/spin]-->stays like this<!--[kept/end]-->

```clojure
{:id :guide/ask
 :on :open
 :fn (fn [_ env ctx] {:keep (env/read "Secret.txt")})}
```

Asks for what it didn't declare: <!--[kept guide/ask]-->stays like this<!--[kept/end]-->

## 17. When someone edits a value

Workspace doesn't stop you typing in a value yet. An edit, there or in another app:

| Where | The edit | What happens |
|---|---|---|
| Between two markers | Any | The next run replaces it |
| Starting a line | A word or number changed, or typed in front | It stops, and is marked. Tap it to **Reconnect** |
| Starting a line | Only `*` to `_`, or where lines wrap | Nothing: it keeps updating |
| Anywhere | The marker deleted | It's ordinary text |
| Anywhere | Copied with its marker | Both update |
| Anywhere | Copied to another document | It's text there, unless that has the action |
| In a column | A filled cell | The next run replaces it |

This one was edited: 42 became "About 42". Tap it, then Reconnect.

- About 42<!--[kept/end guide/people :at #inst "2026-11-29T09:00:00Z" :check jfcwqb]--> people

This one was never run, and already says something, so it's asked about too.

- my own words<!--[kept/end guide/people]--> here

## 18. Mistakes in writing

### Markers

| Written | What happens |
|---|---|
| `A <!--[kept a/b]-->1` | `this kept marker has no <!--[kept/end]--> after it` |
| `A <!--[kept a/b]-->1 B <!--[kept a/b]-->2<!--[kept/end]-->` | `this kept marker has no <!--[kept/end]--> before the next one` |
| `A <!--[kept a/b {:q]-->1<!--[kept/end]-->` | a kept marker can't be read: a bracket or a quote is left open |
| `A <!--[kept a/b :as [:strong]-->1<!--[kept/end]-->` | a kept marker can't be read: a bracket or a quote is left open |
| `A <!--[kept a/b :as]-->1<!--[kept/end]-->` | a kept marker can't be read: ":as" isn't a setting, a keyword and its value |
| `A <!--[kept a/b extra]-->1<!--[kept/end]-->` | a kept marker can't be read: "extra" isn't a setting, a keyword and its value |
| `A <!--[kept a/b :at "soon"]-->1<!--[kept/end]-->` | a kept marker can't be read: "soon" isn't a time, like #inst "2026-11-25T09:00:00Z" |
| `A <!--[kept a/c]-->1<!--[kept/end]-->` | It's read. A run says there's no action a/c in this document |
| `A <!--[kept]-->1<!--[kept/end]-->` | An ordinary comment |
| `A <!-- [kept a/b] -->1<!--[kept/end]-->` | Spaces are fine |
| `A <!--[/kept]-->1` | The old spelling: an ordinary comment |

### Actions

| Written | What it says |
|---|---|
| `{:on :open :fn (fn [] {:keep 1})}` | an action's :id is a keyword, like :geo/place |
| `{:id "a" :fn (fn [] {:keep 1})}` | an action's :id is a keyword, like :geo/place |
| `{:id :a/b}` | an action's :fn is (fn [request env ctx] …) |
| `{:id :a/b :fn 1}` | an action's :fn is (fn [request env ctx] …) |
| `{:id :a/b :fn (fn [a b c d] {:keep 1})}` | :fn takes up to three arguments, [request env ctx], and has a body |
| `{:id :a/b :fn (fn [])}` | :fn takes up to three arguments, [request env ctx], and has a body |
| `{:id :a/b :v 2 :fn (fn [] {:keep 1})}` | this is version 2, and only version 1 can run here |
| `{:id :a/b :fn (fn [] {:keep 1}` | the text ends before the value does (line 1, column 31) |
| `[:a/b]` | an action is a map |
| `{:id :a/b :needs [:read] :fn (fn [] {:keep 1})}` | :needs is a map |

Two with the same name: this document defines a/b twice; the first one is used.

One mistake never stops the rest of the document.

### Where they're put

| Where | What happens |
|---|---|
| A value in code | It's text: nothing runs |
| A value in a link's address | The link breaks |
| A pair first on a line | That line loses its formatting in every app, until its next run makes it the start-of-line kind |
| An action between a table's rows | The table ends there |
| An action between a paragraph's lines | It's two paragraphs |
| An action first on a line of text | That line loses its formatting |
| An action between bullets, not indented | The list splits in two |
| A blank line in an action inside a sentence | The action's text shows |

Other apps show what Workspace does, because they read the same Markdown.

## 19. Permission

| It | Asks first |
|---|---|
| Uses only this document | No, unless Settings says to ask about every action |
| Reads a file, fetches, locates, asks you | Yes, once, for this document on this device |
| Needs something more than was allowed | Yes, again |

**Allow** allows every action here. **Not Now** puts the bar away until the document is next opened. The Actions sheet, in the document's menu, allows or stops each, and **Turn Off All** stops them all. What you choose is for this document on this device, and never shared.

## 20. Limits

| | |
|---|---|
| A run | 10 seconds on iPhone |
| One value made in a run | A cap in bytes, checked before it's made |
| Nesting | 256 deep |
| A template | A fixed amount of work, and 4 MB |
| A line-start value | Looked for over 64 lines |
| An answer from the web | 5 MB, 10 seconds |
| A value's own size, and a file's | No limit yet (#107, #108) |
| Two actions that set each other off | Nothing stops them yet (#111) |
| A document that grows through its own value | Nothing stops it yet (#112) |

## 21. Other kinds of file

**TextBundle and TextPack** hold this in their text, exactly as here.

**A canvas** names its action on a text node, and the value is the node's own text:

```json
{ "nodes": [{ "id": "total", "type": "text", "text": "Total: 42", "x": 0, "y": 0, "width": 200, "height": 60,
              "x-action": "canvas/total" }],
  "x-actions": { "canvas/total": "{:id :canvas/total :on :open :fn (fn [] {:keep \"Total: 42\"})}" } }
```

**A table file** names it on a field, and runs it for each row:

```json
"fields": [{ "name": "cover", "type": "string", "x-action": "books/cover" }],
"x-actions": { "books/cover": "{:id :books/cover :on [:edit \"isbn\"] :fn (fn [{:keys [isbn]}] {:keep isbn})}" }
```

Templates are for Markdown. Neither of the last two runs on iPhone yet.

**Plain text** can't hold one: it has nowhere to hide it.

## 22. Adding to it later

| A later version adds | This one |
|---|---|
| A setting in a marker | Keeps it as it's written |
| A tag | Fails that run, and keeps the last value |
| A key in an action | Ignores it, and keeps it |
| A trigger | Never runs it, and keeps it |
| A new kind of marker | Leaves the comment alone |

Kept through a run, though nothing here knows it: <!--[kept guide/people :later {:deep [1 2]} :tag #u/x "y"]-->0<!--[kept/end]-->

## 23. What works where

| | Spec | Engine | iPhone |
|---|---|---|---|
| Opening, taps, clocks, a moment, a file's change | Yes | Yes | Yes |
| Keeping, showing live | Yes | Yes | Yes |
| Reading files, reading the web | Yes | Yes | Yes |
| Sending to the web | Yes | Yes | Not tried |
| Where this device is, asking a question | Yes | Yes | Always denied |
| Values that start a line, Reconnect | Yes | Yes | Yes |
| Templates | Yes | Yes | Yes. No tint on blocks |
| Table columns and cells | Yes | Yes | Yes. No tint, no taps |
| Canvas and table files | Yes | Yes | No |
| `[:edit ...]` | Yes | Yes | No |
| Values that can't be typed into | Decided | | Not yet |
| Splitting text, patterns | Issues | No | No |
| Math, footnotes, embeds | Reserved | No | No |
| Writing files | Proposed | No | No |
| A workspace's own actions | Not designed | No | No |

Linux runs an earlier version of this, and the Mac and Android run none.

<!--action
{:id :guide/people
 :on :open
 :fn (fn [] {:keep 42})}
-->

<!--action
{:id :guide/cost
 :on :open
 :fn (fn [{:keys [items]} env ctx]
       {:keep (env/format :currency (sum items))})}
-->

<!--action
{:id :guide/list
 :on :open
 :as [:ul value]
 :fn (fn [] {:keep ["Passport" "Charger" "Rain jacket"]})}
-->

<!--action
{:id :guide/rooms
 :on :open
 :fn (fn [] {:keep 7})}
-->

<!--action
{:id :guide/opened
 :on :open
 :fn (fn [_ env ctx] {:keep (env/now)})}
-->

<!--action
{:id :guide/tapped
 :on :tap
 :fn (fn [_ env ctx] {:keep (str "tapped at " (env/now))})}
-->

<!--action
{:id :guide/untold
 :fn (fn [_ env ctx] {:keep (str "also a tap, at " (env/now))})}
-->

<!--action
{:id :guide/minute
 :on [:cron "* * * * *"]
 :fn (fn [_ env ctx] {:keep (env/now)})}
-->

<!--action
{:id :guide/once
 :on [:at "2027-01-01T00:00:00+00:00[Europe/London]"]
 :fn (fn [] {:keep "Happy new year"})}
-->

<!--action
{:id :guide/fresh
 :on :open
 :fresh {:minutes 2}
 :fn (fn [_ env ctx] {:keep (env/now)})}
-->

<!--action
{:id :guide/both
 :on :open
 :fn (fn [] {:keep "this is saved"
             :show "only your screen says this"})}
-->

<!--action
{:id :guide/address
 :on :open
 :fn (fn [] {:keep "12 *High* Street\nDublin\n# not a heading"})}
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
 :as [:span [:strong total] " in " [:em n " rows"]]
 :fn (fn [_ env ctx]
       (let [rows (:rows (env/read "Budget.table"))]
         {:keep {:total (env/format :currency (sum (map :amount rows)))
                 :n (count rows)}}))}
-->

<!--action
{:id :guide/place
 :on :open
 :fresh {:days 1}
 :needs {:fetch ["nominatim.openstreetmap.org"]}
 :as {:default [:span lat ", " lon]
      :link    [:a {:href map} name]}
 :fn (fn [{:keys [q]} env ctx]
       (let [r (first (env/fetch "https://nominatim.openstreetmap.org/search"
                                 {:q q :format "json" :limit 1}))]
         {:keep {:name q :lat (:lat r) :lon (:lon r)
                 :map (str "https://www.openstreetmap.org/?mlat=" (:lat r) "&mlon=" (:lon r))}}))}
-->

<!--action
{:id :guide/ctx
 :on :open
 :fn (fn [_ env ctx]
       {:keep (str (:trigger ctx) " " (:action ctx) " " (:place ctx) " " (:locale ctx))})}
-->

<!--action
{:id :guide/counter
 :on :tap
 :fn (fn [_ env ctx]
       {:keep (+ 1 (or (parse-number (or (:last ctx) "0")) 0))})}
-->

<!--action
{:id :guide/hotel
 :on :open
 :as {:default [:a {:href web} name]
      :price   [:strong price]}
 :fn (fn [] {:keep {:name "The Harbour" :web "https://example.org/harbour"
                    :price "€420" :rooms 3}})}
-->

<!--action
{:id :guide/stay
 :on :open
 :fn (fn [{:keys [Nights]} env ctx]
       {:keep (env/format :currency (* 42 (parse-number Nights)))})}
-->

<!--action
{:id :guide/rate
 :on :open
 :fn (fn [{:keys [City rate]}] {:keep (str City " at " rate)})}
-->

<!--action
{:id :guide/typo
 :on :open
 :fn (fn [_ env ctx] {:keep (cuont [1 2 3])})}
-->

<!--action
{:id :guide/sum
 :on :open
 :fn (fn [_ env ctx] {:keep (+ 1 "a")})}
-->

<!--action
{:id :guide/spin
 :on :open
 :fn (fn [_ env ctx] {:keep (reduce + (range 100000000))})}
-->

<!--action
{:id :guide/ask
 :on :open
 :fn (fn [_ env ctx] {:keep (env/read "Secret.txt")})}
-->

## Reference Links

### Twitter:
- https://developer.twitter.com/en/docs/tweets/timelines/api-reference/get-statuses-user_timeline
- https://stackoverflow.com/questions/8471489/find-all-tweets-from-a-user-not-just-the-first-3-200
- https://twitter.com/BernieSanders/status/1278779710948945921
- https://twitter.com/BarackObama/status/1288939275334057984
- https://twitter.com/JoeBiden/status/1289964174575976449
- https://twitter.com/realDonaldTrump/status/1289741750680993794

### DB:
- https://stackoverflow.com/questions/38481829/postgresql-character-with-byte-sequence-0xc2-0x81-in-encoding-utf8-has-no-equ

### Server:
- https://stackoverflow.com/questions/33748847/how-do-i-update-ejs-template-ajax
- http://expressjs.com/en/api.html#res.json
- https://stackoverflow.com/questions/3297048/403-forbidden-vs-401-unauthorized-http-responses
- https://medium.com/hashmapinc/rest-good-practices-for-api-design-881439796dc9
- https://softwareengineering.stackexchange.com/questions/380792/implementing-heartbeat-using-rest-api
- https://en.wikipedia.org/wiki/Cryptographic_nonce

### SSE:
- https://html.spec.whatwg.org/multipage/server-sent-events.html#eventsource-push
- https://www.html5rocks.com/en/tutorials/eventsource/basics/
- https://apifriends.com/api-streaming/server-sent-events
- https://stackoverflow.com/questions/24564030/is-an-eventsource-sse-supposed-to-try-to-reconnect-indefinitely
- https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events
- https://www.html5rocks.com/en/tutorials/eventsource/basics/

### Redis:
- https://redis.io/topics/introduction
- https://redis.io/topics/replication
- https://redis.io/topics/cluster-spec

### JS:
- https://medium.com/poka-techblog/simplify-your-javascript-use-map-reduce-and-filter-bd02c593cc2d
- https://pawelgrzybek.com/til-the-power-of-json-stringify-replacer-parameter/
- https://stackoverflow.com/questions/48366563/es6-singleton-vs-instantiating-a-class-once
- https://stackoverflow.com/questions/1479319/simplest-cleanest-way-to-implement-singleton-in-javascript
- https://www.geeksforgeeks.org/objects-in-javascript/
- https://www.geeksforgeeks.org/map-vs-object-in-javascript/
- https://stackoverflow.com/questions/18541940/map-vs-object-in-javascript
- https://medium.com/front-end-weekly/es6-map-vs-object-what-and-when-b80621932373
- https://medium.com/@yyang0903/static-objects-static-methods-in-es6-1c026dbb8bb1

### UX:
- https://css-tricks.com/snippets/css/complete-guide-grid/
- https://css-tricks.com/snippets/css/a-guide-to-flexbox/
- https://responsivedesign.is/articles/difference-between-sass-and-scss/
- https://gridbyexample.com/examples/example1/
- https://gridbyexample.com/examples/page-layout/
- https://gridbyexample.com/examples/example14/
- https://developer.mozilla.org/en-US/docs/Web/CSS/repeat
- https://www.w3schools.com/css/css3_box-sizing.asp
- https://css-tricks.com/almanac/properties/g/grid-rows-columns/

### Misc + /r/place:
- https://redditblog.com/2017/04/13/how-we-built-rplace/
- https://www.reddit.com/r/redditdata/comments/6640ru/place_datasets_april_fools_2017/
- https://www.reddit.com/r/redditdata/comments/81gude/the_evolution_of_data_at_reddit/
- https://redditblog.com/2018/02/28/the-evolution-of-data-at-reddit/
- https://a16z.com/2020/04/18/its-time-to-build/

---

### Lessons:
1. Working on this project has made me realize that you can actually go a long, long way in programming/web-dev without knowing what you're actually doing. Eg. An apt comparison is trading options. Tons of people trade options online completely ignorant of 'assignment risk' or actually knowing what they're doing. (And Robinhood lets them do it!)

2. Writing proper tests changes the whole way you think about software development. Knowing you must write tests forces you to code a very specific way.

---

### Motivations:
1. I was looking for an excuse to learn `node.js`.  This was it!  Needed to learn entirely from scratch though.
2. Was also looking for an excuse to learn a push technology. Found `SSE`. (Alternative candidate was `web sockets`.) Finally decided to use `SSE` here though.
3. Wanted to see how minimally I could build out a webapp in 2020. Deliberately tried to use as few libraries as possible. Eg. No `jQuery`!
4. Additionally, from my previous experience with Django, I realized that learning is ORM is actual work! Even if the ORM does lots of 'magic' for you behind the scenes, you still need to learn its syntax (eg. What to do on conflict, upserts, aggregation selects, etc). Thus, if I had to learn something new anyway, I figured I might as well use this chance to actually properly learn psql syntax!
5. I hope Rittr can be a `"model project"`-- ie. I take the time to actually do everything correctly (write tests! Email auth! A real `JSON REST API`! Proper error codes! `CI/CD`! `GitHub Workflow Actions`! Etc) so I can forever reference it in the future for best practices.
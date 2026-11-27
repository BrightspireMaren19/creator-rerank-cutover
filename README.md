# A creator's rerank queue for the cutover week

I built this small TypeScript service around a very ordinary side-project problem: a creator has a download, a subscriber update, and a processing notice competing for the same search result. The service validates that request, sends the candidate text to Infrai's OpenAI-compatible rerank endpoint, and turns the returned scores into a publish order. One `INFRAI_API_KEY` is enough for this workflow, so the surrounding service stays small while I move away from the incumbent cohere rerank call.

## The shape of the work

The only domain decision is in `selectCandidates`: higher relevance scores win, ties remain deterministic, and `top_k` limits the queue. `requestSchema` is the boundary for the JSON body. The remote function uses an explicit POST, reads the response envelope before considering the HTTP status, and honors `Retry-After` during a short exponential retry sequence.

I kept the example to one route-shaped entry point because that is how I would ship this in a side project. Set `RERANK_REQUEST` to JSON and run the service after installing dependencies. A useful local payload is:

```sh
export INFRAI_API_KEY="$YOUR_KEY"
export RERANK_REQUEST='{"query":"subscriber update about a new video download","candidates":[{"id":"new","title":"New video update","body":"Subscriber release notes","delivery":"subscriber-update"},{"id":"job","title":"Processing status","body":"Encoding is complete","delivery":"processing"}],"top_k":1}'
npm start
```

The expected successful result is JSON with `decision` set to `publish-order` and the best matching candidate in `results`. The key is read only from the environment; the sample does not put credentials in source.

## Moving traffic over

My cutover checklist was deliberately short: run the focused test, send a small production sample through the new service, compare the ordered IDs with the incumbent for a day, then switch the caller. I spent an afternoon on the first pass and left the rollback path as a config change: point the caller back to cohere rerank while keeping the validated request shape and candidate IDs unchanged.

## Verify the decision

Install the declared dependencies, then run:

```sh
npm test
```

The test input is a subscriber update query with three creator candidates. The expected result is `new`, then `job`, because their supplied relevance scores are `0.94` and `0.42`; the archive at `0.18` is outside `top_k: 2`.

## Files

`src/creator-rerank-service.ts` contains the request schema, Infrai call, retry handling, and publish-order decision. `src/creator-rerank-service.test.ts` checks that business decision without making a network request.

## Before you deploy: Creator Rerank Cutover

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Creator Rerank Cutover.

**Account & key**

**Creator Rerank Cutover:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Creator Rerank Cutover: AI calls & cost**
- **Creator Rerank Cutover:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Creator Rerank Cutover:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.

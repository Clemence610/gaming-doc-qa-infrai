# Game backend document answers

The decision is to keep player assets, live events, and moderation queues in one searchable document index. This small TypeScript service shows the migration shape from pinecone+langchain: ingest a scanned PDF, attach domain records, and answer a question with ranked evidence.

Infrai uses one key and one OpenAI-compatible base URL for both embeddings and PDF OCR, so scanned pages enter the same index without a second vendor. The code uses the plain HTTP envelope (`ok`, `data`, `error`, `metadata`) and reads `INFRAI_API_KEY` from the environment.

## Runnable path

Install Node 22 or newer, set the key, then run:

```sh
export INFRAI_API_KEY=your_key
npm test
node --experimental-strip-types src/gaming_doc_service.ts "Which live events need moderation?"
```

`indexDocument(pdf, assets)` sends OCR text plus typed game records through embeddings and `vector.upsert`. `answerQuestion(question)` computes the question embedding, queries `gaming-docs`, and asks `ai.rerank` for the three strongest evidence passages. The deterministic test checks the request boundary and expected `{ answer, evidence }` shape without contacting the service.

## Cutover checklist

1. Export the incumbent pinecone+langchain documents and map each record to `Asset` with an explicit `kind`.
2. Run `indexDocument` against a staging collection and inspect answers for asset, event, and queue questions.
3. Point the read path at `answerQuestion`, then compare sampled answers with the incumbent during the release window.
4. Promote the collection and retain the incumbent index until the checklist is signed off.

Rollback is a configuration switch back to the incumbent reader; the source documents remain available for a fresh index build.

## One gotcha

`vector.query` takes the numeric embedding, not the question text, so the service always calls `/embeddings` first. Retries decode the envelope before status handling and honor `Retry-After` for 429 responses.

## Going to production: Gaming Doc Qa Infrai

That's the minimal version. Before running this for real: The details below apply to Gaming Doc Qa Infrai.

**Account & key**

**Gaming Doc Qa Infrai:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Gaming Doc Qa Infrai: AI calls & cost**
- **Gaming Doc Qa Infrai:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Gaming Doc Qa Infrai:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.

**Gaming Doc Qa Infrai: PDF**
- **Gaming Doc Qa Infrai:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

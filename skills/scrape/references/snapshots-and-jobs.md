# Snapshots and jobs - a trigger returned an id

Answers the question "the call came back with an id instead of data, so what do I do with it".

Both scraping paths are asynchronous by default. Their trigger endpoints return an id, not records. The synchronous doors (`POST /dca/crawl`, `POST /datasets/v3/scrape`) return records only when the job finishes inside their window, and an id otherwise. The two paths return different kinds of id, and the two are read through different endpoints.

## Which id is this

| Id looks like | Came from | Read it with |
|---|---|---|
| `sd_abc123...` or `s_abc123...` | Web Scraper API trigger, or any `bdata pipelines` run | `datasets/v3` progress and snapshot |
| `c_abc123...` | `bdata scraper create` | Nothing. This is a scraper template (`collector_id`), not a job. `bdata scraper run` polls and prints the records itself. Only a raw REST trigger hands back a job id to read. |
| `j_abc123...` | `POST /dca/trigger`, or a `--urls` / `--input-file` batch | `GET /dca/log/{job_id}` for status, `GET /dca/dataset?id=` for records |
| Anything else | `POST /dca/trigger_immediate` (one URL) returns a `response_id` | `GET /dca/get_result?response_id=` |

## Web Scraper API snapshots

Two endpoints, both authenticated with `Authorization: Bearer $BRIGHTDATA_API_KEY`.

```
GET https://api.brightdata.com/datasets/v3/progress/<snapshot_id>    poll until status is ready
GET https://api.brightdata.com/datasets/v3/snapshot/<snapshot_id>?format=json    the records (NDJSON without format)
```

From the CLI, wait for the job, then read the records:

```
bdata pipelines status <snapshot_id> --wait
bdata pipelines results <snapshot_id> -o records.json
```

`--timeout <seconds>` defaults to 600 or `BRIGHTDATA_POLLING_TIMEOUT`, and `-o <path>` writes the records to a file.

A poll timeout only stops the waiting. The job keeps running on Bright Data's side, so reading the same id again later picks it up.

To stop a running snapshot, send `POST https://api.brightdata.com/datasets/v3/snapshot/<snapshot_id>/cancel`. A cancelled snapshot delivers no data, and one that has finished collecting cannot be cancelled.

## Scraper Studio jobs

Two endpoints. One tells you how the job is going, the other hands over the records.

```
GET https://api.brightdata.com/dca/log/{job_id}                            status and counters, never records
GET https://api.brightdata.com/dca/dataset?id=<collection_id>               the records, once the job is done
```

Batch collection ids start with `j_` and read through `/dca/dataset`. A single-URL run from `/dca/trigger_immediate` hands back a `response_id` instead, and its records come from `GET /dca/get_result?response_id=`. The two id kinds do not cross.

These are the fields worth reading in the `GET /dca/log/{job_id}` response. Another field, `trigger`, holds the account's login email, so never paste a raw job log into shared output.

| Field | Meaning |
|---|---|
| `status` | Whether the job is running, done, or failed |
| `inputs` | How many inputs went in |
| `lines` | How many output records came out |
| `fails` | How many inputs failed |
| `pages` | How many pages were loaded |
| `navigations` | How many navigations the browser made |

Cost questions belong to the `billing` skill, not here.

Batch collections stay downloadable for 16 days, real-time collections for 7. After that the data is gone unless a delivery destination was configured.

## Delivery options, and the line the agent does not cross

Results do not have to come back through the API. Both paths can push them to a webhook or to storage such as Amazon S3, Google Cloud Storage, Azure, Snowflake or SFTP.

| Rule | Why |
|---|---|
| Delivery is set up once, by a person, in the control panel | The API also takes per-request delivery (`endpoint` or `deliver`), but the agent never uses it |
| The agent never configures it | The agent has no business writing to someone's bucket |
| The agent never asks for cloud credentials | An S3 key or a Snowflake password has no place in a chat transcript |
| The default is local | The agent polls, downloads, and writes files in the user's project |

If a user asks for results in their warehouse, the answer is that they set the destination up once in the control panel and the platform delivers there from then on.

## Never promise instant

A trigger is not an answer. State the choice, say the job is running, and let it run. Expect 30 seconds to several minutes.

Where the key lives and what a refused call means: see the `agent-onboarding` skill.

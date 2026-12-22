# poliz

poliz is a re-sender for recorded web traffic, loading a HAR export and reissuing chosen calls with your edits.

## From capture to reproduction

Some failures only show up with the exact calls and headers a browser produced. Manual copy and paste drops sequencing and goes stale. A saved capture preserves everything as a unit.

## Usage

```sh
poliz list checkout.har
poliz send checkout.har --host localhost:8000 --match '/v2/orders'
poliz send checkout.har --diff --set "header:X-Api-Key=$API_KEY"
```

`list` numbers each request with its method, status, size and time. Selection works by number, range or pattern.

## Safety first

Only GET and HEAD requests are sent unless `--allow-write` is given. Replaying a captured POST can place a second order or delete something again. Requests are also never sent to the original host unless `--original-host` is passed, so the default failure mode is a refusal.

## Changing requests

`--set` overrides a header, query parameter or JSON body field. Environment substitution keeps credentials off the command line record. Removing headers one by one reveals which matter.

## Comparing responses

The comparison sets fresh replies against captured ones. JSON bodies are compared structurally, and fields that always change such as timestamps can be ignored by path. The result is a short report of real behavioural differences.

## Carrying values forward

Later calls commonly depend on something the first returned. `--extract name=body.data.id` captures it and `{name}` in subsequent requests is replaced, including inside recorded URLs when the old value is found there. Without this a replay fails at the second step for reasons unrelated to the bug.

## Handling the file

A HAR contains cookies and tokens in clear text. `poliz scrub` writes a copy with authorisation headers, cookies and common secret fields replaced, which is the version to attach to a ticket. Response bodies may still hold personal data, so read it before sending.

## Timing

Requests are sent one after another by default. `--preserve-timing` reproduces the original gaps, useful for bugs that depend on overlapping calls, and `--parallel` reproduces the concurrency recorded in the capture. It is not a load testing tool and caps repetition at one hundred.

## Exit status

It exits 0 if every sent request matched expectations, 1 if any differed and 2 if the archive could not be parsed.

## Large captures

A browsing session can hold thousands of entries, mostly images, fonts and analytics beacons. `--api-only` keeps requests whose response was JSON or XML, which usually reduces the list to the handful that matter.

## Exporting

The curl subcommand renders one call as a shareable command line, credentials swapped for placeholders. Header sequence matches the original.

## Installing

It is a small command with no browser extension to add.

## Scripted use

All commands accept `--json`, so results can be collected and compared by another program.

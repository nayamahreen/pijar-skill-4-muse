# vAPI feedback: async image job statusUrl token is redacted in CLI output

Date: 2026-12-27
Device/client: Linux VM, vapi-network CLI 0.22.2, linked agent wallet on Base.

## Steps
1. Paid for Nano Banana Pro via vAPI images Call ($0.60). Payment settled on Base.
2. Response was HTTP 202 with a jobId, state "queued", pollAfterSeconds, and a statusUrl whose token was redacted in CLI output.
3. Tried to poll the job result from the CLI.

## Expected result
A CLI command or usable status URL to fetch the finished image.

## Actual result
The statusUrl token is redacted and there is no documented poll command. Receipts prove payment but do not return the generated image URL, so a paid async job's result cannot be retrieved from the CLI.

## Suggested improvement
Add a polling command such as `vapi pay --job <jobId>`, or include the final image URL in `vapi receipts` once the job completes.

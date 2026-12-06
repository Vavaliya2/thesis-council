# Thesis Council performance revision

This revision implements the source-level optimizations validated against the supplied audit.

## Applied

1. Removed the synchronous Google Fonts stylesheet and third-party font preconnects. The UI now uses native system font stacks; this avoids external font requests but may slightly change typography across operating systems.
2. Added a layout-matched loading shell for returning users and new key submissions. Workspace loading is no longer blocked by the separate provider-health request.
3. Changed council polling to update only the `#councilOutputs` region. It no longer reconstructs the complete app DOM every 1.8 seconds, so the human-direction textarea and its focus remain intact while a job runs.
4. Changed council job polling to read job state and the three provider result blobs concurrently with `Promise.all`.
5. Added Netlify CDN caching for successful Crossref/OpenAlex search responses: 24-hour shared cache freshness plus up to 7 days stale-while-revalidate. The cache key varies by full query string and Authorization header. Partial index failures and rejected requests are not cached.
6. Removed the custom one-hour static asset cache header and relies on Netlify's atomic deploy/static asset caching defaults.
7. Deliberately did not copy thesis workspace contents into browser localStorage/sessionStorage. The source remains private and in-memory on the client after authentication.

## Not changed

- Blob storage remains in `eu-central-1` (Frankfurt). Changing a Netlify Blobs region does not migrate existing data, so do not change this setting without a data migration.
- Functions region was not changed. Netlify currently identifies Functions regions using airport codes (default `cmh` for Ohio; Frankfurt is `fra`); custom Functions regions are listed for Pro and Enterprise plans. The `us-east-2` code applies to Netlify Blobs, not the Functions region setting.
- No image CDN is configured because the current UI has no raster images to optimize.

## Validation performed

- `node --check` passed for all frontend JavaScript and Netlify Function modules.
- `netlify.toml` parsed successfully with Python's TOML parser.
- `package.json` parsed successfully.
- Mocked research endpoint tests passed: authorized successful responses receive the intended CDN headers, partial index failures do not receive cache headers, and unauthenticated requests are rejected and not cached.
- A mocked Blob store test confirmed that the job-state read and all three result reads are concurrent (four concurrent reads observed).

No production Lighthouse run or real Netlify deployment test was performed. Re-run Lighthouse and verify `Cache-Status` after deploying this package.

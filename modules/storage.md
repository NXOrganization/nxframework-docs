# Storage

Storage is the platform's object store: where the product keeps files such as documents and
uploads. Every app talks to it through the S3 API, so the same code runs on the built-in store
(alpha) and on a provider's S3 (beta and production).

| | |
|---|---|
| Alpha | The built-in store: SeaweedFS in the container `storage-s3`, plus `s3-init`, a one-shot container that creates the buckets. Image `chrislusf/seaweedfs:4.54` (public and pinned; not a framework image). |
| Beta and production | A provider's S3-compatible store (AWS S3, DigitalOcean Spaces, Google Cloud Storage, or Azure through an S3 gateway). Nothing runs on your server. |
| Addresses (built-in store) | Apps: `http://storage-s3:8333` on the internal Docker network. Browsers: `https://s3.nxframework.localhost` locally, `https://s3.<alpha domain>` on an alpha server, through the [router](modules/router.md). |
| Data (built-in store) | The Docker volume `<slug>-storage-data` (`storage-data` on installs from before per-project volumes) |
| Settings | The *Object storage* section of `Installer/secrets.env`; on the host, the stack folder `~/<slug>/storage` (written by `install.bat`) |

## What it does for you

- **One code path everywhere.** `S3_ENDPOINT` picks the store, not the code. Empty means the
  built-in store; a URL means that provider.
- **A guard against the wrong store.** Alpha must use the built-in store, and beta and
  production must use a provider. If they do not match, the install stops before it writes the
  storage stack, so test data never lands in a real bucket and the test store never stands in
  for the real one.
- **One bucket per module that keeps files.** Today that is the product's bucket, `product`.
- **Direct uploads and downloads.** The app hands the browser a signed link
  (a presigned URL), and the browser fetches or uploads the file itself. On alpha the app's own
  calls stay on the internal network; only the signed links go through `s3.<domain>`.
- **Locked down by default.** No anonymous reads: every object needs a signed link. Only
  `https://app.<domain>` may fetch objects from a browser (CORS). A write to a bucket that does
  not exist fails: the install creates the buckets, the apps do not.
- **Each app has its own key.** On the built-in store the product gets a key that can read,
  write and list its own bucket and nothing else: it cannot reach another bucket, or create or
  delete one. The admin key (`S3_ACCESS_KEY`) only creates the buckets.
- **Test data only on the built-in store.** It has no encryption at rest. That is fine for
  made-up data and never for real records.

On a server running the built-in store, the mail module's Inbox nightly backup also writes to it,
in its own bucket `mail-inbox-backup` with a key that can reach only that bucket
([user guide, chapter 15](user-guide-15-keep-it-safe-and-backed-up.md#the-webmails-nightly-backup)).

## What you set

All in `Installer/secrets.env`. Use `BETA__<KEY>` or `PROD__<KEY>` for a value that only one
environment should get, so alpha keeps an empty `S3_ENDPOINT`.

| Key | Built-in store (alpha) | Provider (beta, production) |
|---|---|---|
| `S3_ENDPOINT` | Leave empty | The provider's https URL, e.g. `https://s3.<region>.amazonaws.com`, `https://<region>.digitaloceanspaces.com`, `https://storage.googleapis.com` |
| `S3_REGION` | Leave empty (`us-east-1`) | The bucket's region; `auto` on Google Cloud |
| `S3_ACCESS_KEY`, `S3_SECRET` | Optional: `storage-dev` and a generated secret when empty. Pin them (below). | Required: a key scoped to your buckets |
| `PRODUCT_S3_ACCESS_KEY`, `PRODUCT_S3_SECRET` | Optional: `product-app` and a generated secret when empty, limited to the product's bucket. | Recommended: a key that can reach the product's bucket only. Set both or neither; with neither the product uses `S3_ACCESS_KEY` and the install warns. |
| `STORAGE_BUCKETS` | The buckets `s3-init` creates, separated by spaces (default `product`) | Not created for you. The install lists them as the buckets you must create. |
| `PRODUCT_S3_BUCKET` | The bucket the product uses (default `product`). It must be in `STORAGE_BUCKETS`. | The provider bucket's real name, when it is not `product` |

`/target` writes `MOVEFROM_<ENV>__S3_*` keys when an environment moves between servers. Do not
edit those by hand.

## Everyday jobs

### Alpha: nothing to do

`/install alpha` starts `storage-s3`, creates the buckets and gives every app the endpoint and key.

### Pin the built-in store's key

The first install generates `S3_SECRET`, keeps it on the host, and warns you to pin it. To pin it:

1. On the host (in the WSL Ubuntu shell on Windows), the value is in
   `/var/lib/nxframework/secrets/s3-secret`.
2. Put `S3_ACCESS_KEY=storage-dev` and that value as `S3_SECRET` in `secrets.env`.

The product's own key works the same way: `/var/lib/nxframework/secrets/product-s3-secret`, pinned
as `PRODUCT_S3_ACCESS_KEY=product-app` and `PRODUCT_S3_SECRET`.

The install never prints the secret. To change it later, set a new value in `secrets.env` and run
`/install alpha`: the store and every app get the new pair, and existing files stay readable. Any
other tool that holds the old pair is refused until you give it the new one.

### Set up a provider store (beta or production)

1. **BAA first** if real health records will be stored there ([user guide, chapter 11](user-guide-11-put-it-on-a-server.md#where-a-stage-can-run)).
2. **Create the bucket(s)** at the provider, one per name in `STORAGE_BUCKETS` (by default just the
   product's), in the same region as the server.
3. **Set each bucket up:** default encryption on, versioning on, public access blocked, and CORS
   that allows `https://app.<domain>` only. These are bucket settings: the install cannot set them
   for you, and it reminds you.
4. **Create a key** that can reach those buckets only.
5. **Record it** with `/target <env> <provider>`, or set `<PFX>__S3_ENDPOINT`, `<PFX>__S3_REGION`,
   `<PFX>__S3_ACCESS_KEY` and `<PFX>__S3_SECRET` yourself (`<PFX>` is `BETA` or `PROD`).
   Then make a second key that can reach **only the product's bucket** and put it in
   `<PFX>__PRODUCT_S3_ACCESS_KEY` / `<PFX>__PRODUCT_S3_SECRET`, so the app never holds the key that
   reaches every bucket.
6. `/install <env>`.

The provider steps, click by click: [DigitalOcean](builders/servers.md#digitalocean),
[AWS](builders/servers.md#aws), [Azure](builders/servers.md#azure),
[Google Cloud](builders/servers.md#google-cloud).

### Add a bucket for a module

A module that starts keeping files gets its own bucket (knowledge/storage.md).

1. Add its name to `STORAGE_BUCKETS` (lowercase letters, digits, `.` and `-`; names separated by
   spaces).
2. `/install alpha` creates it on the built-in store. An existing bucket is left as it is.
3. On each provider, create it by hand as above.

### Move an environment to another server

`/target` offers to move the data; `deploy.ps1 move-data` copies the buckets after the databases
([Move a stage to another server](user-guide-11-put-it-on-a-server.md#move-a-stage-to-another-server)). It cannot move between the
built-in store and a provider store: copy those by hand (for example with rclone).

### Backups

The database capture tool does not include files. On alpha they are test data in the volume.
For production, rely on the provider: versioning, and the provider's own backup or replication
([user guide, chapter 15](user-guide-15-keep-it-safe-and-backed-up.md#what-is-backed-up-stage-by-stage)).

## Checking it works

1. **The install output.** Built-in store: `Storage stack is up: storage-s3 healthy`. Provider:
   `Storage stack skipped — this box uses the EXTERNAL object store`, followed by the buckets it
   expects. On a server, the final summary also has an `Object store` line with the endpoint
   and buckets.
2. **On the host** (alpha; in the WSL Ubuntu shell on Windows):

   ```bash
   sudo docker ps --filter name=storage-s3                  # Up ... (healthy)
   cd ~/<slug>/storage && sudo docker compose logs s3-init  # "bucket product created" or "... already exists (untouched)", then "buckets ready"
   ```

3. **In the product:** upload a file and open it again. On alpha the browser fetches it from
   `s3.<domain>`.

## When something goes wrong

| Symptom | Likely cause | Fix |
|---|---|---|
| Install stops: "DEPLOY_ENV=alpha but S3_ENDPOINT is set" | A provider endpoint set for every environment | Move it to `BETA__S3_ENDPOINT` / `PROD__S3_ENDPOINT` and leave `S3_ENDPOINT` empty |
| Install stops: "DEPLOY_ENV=beta (or production) but no S3_ENDPOINT is set" | No provider store recorded for that environment | Set up a provider store (above) |
| Install stops: "S3_ENDPOINT=… is set (external object store) but S3_ACCESS_KEY/S3_SECRET are not" | Provider keys missing | Add them for that environment |
| Install stops: "STORAGE_BUCKETS entry '…' is not a valid S3 bucket name" | Capitals, commas or other characters in the list | Lowercase letters, digits, `.` and `-`, separated by spaces |
| Blocker "Storage is DOWN: 'docker compose up' failed" | The storage stack could not start | Run the command in the message to see the error, fix it, re-run the install |
| "storage-s3 did not report healthy within 60s" | SeaweedFS is still starting, or failed | `sudo docker logs nxframework-storage-s3`; re-run the install once it is healthy |
| The product cannot write a file: the bucket does not exist | `PRODUCT_S3_BUCKET` is not in `STORAGE_BUCKETS` (alpha), or the bucket was not created at the provider | Add it to the list and re-install, or create it at the provider |
| The browser reports a CORS error on upload or download | The provider bucket's CORS does not allow `https://app.<domain>` | Fix the bucket's CORS at the provider |
| `s3.<domain>` answers 502 on alpha | `storage-s3` is down | `sudo docker ps`, `sudo docker logs nxframework-storage-s3`, re-run the install |
| `s3.<domain>` answers 502 on beta or production | There is no built-in store there | Nothing: no one uses that address there |
| A single upload over 200 MB fails on alpha | The router accepts at most 200 MB per request on `s3.` (a limit of alpha's `s3.` address only) | Upload large files in parts (an S3 multipart upload) |
| Install warns "An old storage-minio container exists" | A box from before SeaweedFS | Copy out what you need, then `sudo docker rm -f storage-minio`; nothing is migrated |

## More detail

- Setup in the user guide: [File storage](user-guide-4-connect-outside-services.md#file-storage),
  [Where a stage can run](user-guide-11-put-it-on-a-server.md#where-a-stage-can-run).
- The rule every module follows (buckets, the portable S3 calls): knowledge/storage.md.
- Why the store is chosen by endpoint: ADR 0007 (`Installer/_my_stuff/generated_docs/adr/0007-object-store-by-endpoint.md`).
- Settings, health checks and failures: Installer operations (`Installer/_my_stuff/generated_docs/operations.md`).
- Moving data between servers: move-data (`Installer/_my_stuff/generated_docs/modules/move-data.md`).
- The `s3.` address on the router: router nginx docs (`router/_my_stuff/generated_docs/modules/nginx.md`).
- Every key: Installer/secrets.env.template.

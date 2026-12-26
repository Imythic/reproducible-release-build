# Task 2: Reproducible Release Build

Kathavan Audio Pvt Ltd and everything in this repository is fictional, created for a Torodo internship task.

- **Upload 2 (the Linux CI build) is the one running on prod-api-01.** All 31 of its files match the production fingerprints. Upload 1 matches only 3.
- **The cause I fixed is the build time.** `build.py` used the clock, so every build had different timestamps. It now uses the commit's date.

The first commit, `Starter code for kathavan-api 2.15.0, unchanged`, is the starter code as given, without the CI workflow file in `.github/`, which isn't needed for this task. The second commit holds the fix and these results.

---

## 1. The story

On 27 November two different files named `kathavan-api-2.14.0.tar.gz` were uploaded to the artefact store:

- **upload-1** was built by Lipsa on her Windows laptop at 18:44 and deployed to staging.
- **upload-2** was built by the CI server (build #412) at 18:51 and deployed to production at 19:05.

Staging reported `"debug": true` and production reported `false`, even though both claimed to be version 2.14.0.

## 2. Comparing the two uploads

```
$ sha256sum evidence/upload-*/kathavan-api-2.14.0.tar.gz
a24028e9b1588e15362e6880b4878a250357be8dc64ea23181ac9b547e326735  evidence/upload-1/kathavan-api-2.14.0.tar.gz
607c90e4d0dad15c25f5fe59b4458882531de9507f266d3e0b1896a15089848f  evidence/upload-2/kathavan-api-2.14.0.tar.gz
```

I compared them with `python tools/inspect_artifact.py --diff upload-1 upload-2`. The full output is in [results/compare-uploads.txt](results/compare-uploads.txt).

| Difference | Upload 1 (Windows laptop) | Upload 2 (Linux CI) |
|---|---|---|
| Extra files | `config/local-overrides.json` and `tests/__pycache__/test_app.cpython-310.pyc` | none |
| Line endings | CRLF (Windows) in the text files, for example `app.py` and `build.py` | LF (Linux) |
| `BUILD-INFO.json` | built by `lipsa@LAPTOP-K7Q2M`, Python 3.10.11 (MSC), `C:\Users\lipsa\...` | built by `ci@build-runner-02`, Python 3.10.12 (GCC), `/home/ci/...` |
| Times | built 13:12 UTC (gzip header and file times) | built 13:20 UTC |
| File owner and permissions | uid/gid 0, mode `0o666` | uid/gid 1001 `ci`, mode `0o644` |
| File order inside the tar | different order | different order |

28 of the 31 files the two uploads share have different content. Most of those differ only in line endings.

**Why staging had `"debug": true`:** upload 1 contains Lipsa's `config/local-overrides.json`, which says `"debug": true` and "Must never be shipped". `src/kathavan_api/config.py` loads that file if it exists (lines 19–35), so the laptop build switched debug on. The file is in `.gitignore`, so it is never committed. But `build.py` packs everything in the folder, so it ended up in the laptop's artefact anyway.

## 3. Which upload is live

I checked each upload against the server's list with `python tools/inspect_artifact.py <upload> --against evidence/prod-api-01_release-2.14.0.sha256`.

| | Same hash | Different hash | Only in artefact | Only on server |
|---|---|---|---|---|
| upload-1 | 3 | **28** | 2 | 1 (`.deployed`) |
| upload-2 | **31** | **0** | **0** | 1 (`.deployed`) |

Full output: [results/upload-1-vs-production.txt](results/upload-1-vs-production.txt) and [results/upload-2-vs-production.txt](results/upload-2-vs-production.txt).

Here are three of the matching fingerprints:

```
file                         production (prod-api-01)                                           upload-2                                                           upload-1
src/kathavan_api/app.py      88023cbf5cfe37fb9963a34dac44af6e97eaa88be301fa406f36b6117e0f8f29   88023cbf5cfe37fb9963a34dac44af6e97eaa88be301fa406f36b6117e0f8f29   53285cf1fbde0c15e6bd3b71b7be547f8f5358848f2838dfb46b921398dcd85a
BUILD-INFO.json              06c0233484db09a96a31999e8597e46c67a5065b43f7c5a85ee6d931e2373aae   06c0233484db09a96a31999e8597e46c67a5065b43f7c5a85ee6d931e2373aae   580a6af5cf0f0374da6f5aca26c476f73dadaa12d5641912833f285d45c97ffe
MANIFEST.json                b0ab00c2bb3e98746f683355e1bb10085ae5cfe7599409fdd4717513841f1580   b0ab00c2bb3e98746f683355e1bb10085ae5cfe7599409fdd4717513841f1580   463e8079be01869f6a58fb3e012e70e69b60cc647d1bdffcfd56fd19221f1449
```

The only file on the server that is not in upload 2 is `.deployed`. It is a marker the deploy bot writes after unpacking a release, so it was never part of either artefact. Production also does not have `config/local-overrides.json`, which matches its `"debug": false`.

## 4. Building twice, before the fix

```
$ python build.py   # build 1
sha256 e8c3eddce8b917dae16e2478651ebb18de20a03631dd896855c6712a9924137f
$ python build.py   # build 2
sha256 4c20014f033620656bb0f3c2cc6d551978041b040246b7fcf1d33d8f879fdb55
```

The hashes are different, even though nothing changed between the two builds. Here is what `inspect_artifact.py --diff` reported (full output in [results/2-builds-before-fix.txt](results/2-builds-before-fix.txt)):

```
RESULT: DIFFERENT
  - gzip header mtime: 1798243644 (2026-12-26 00:07:24 UTC) vs 1798243648 (2026-12-26 00:07:28 UTC)
  - member order differs: ...
  - mtime differs in 7 of 38 common members, e.g. .../templates/index.html: 2026-12-26 00:07:23 UTC vs 2026-12-26 00:07:27 UTC
  - content differs in 2 of 38 common members:
    kathavan-api-2.15.0/BUILD-INFO.json: JSON keys with different values: build_id, built_at
    kathavan-api-2.15.0/MANIFEST.json: same JSON data, different formatting
```

## 5. The cause I removed: the build time

The time got into the artefact in three places:

1. **`built_at` in BUILD-INFO.json** came from `datetime.datetime.now()`.
2. **Each file's timestamp in the tar** was copied from the disk. The tidy step and `compileall` rewrite some files on every build, so those timestamps changed.
3. **The gzip header** holds a timestamp, and `tarfile.open(out, "w:gz")` fills it with the current time.

The fix in [build.py](build.py) adds a `source_date()` function. It takes the time from `SOURCE_DATE_EPOCH` if that is set, which is the standard convention from reproducible-builds.org. If it isn't set, it uses the commit time of `HEAD` (`git log -1 --format=%ct`). If git isn't available, it uses a fixed date. All three places now use this one value:

```diff
-        "built_at": datetime.datetime.now().astimezone().isoformat(timespec="seconds"),
+        "built_at": datetime.datetime.fromtimestamp(epoch, datetime.timezone.utc).isoformat(timespec="seconds"),
```

```diff
-    with tarfile.open(out, "w:gz") as tar:
-        for rel in list(files) + ["BUILD-INFO.json", "MANIFEST.json"]:
-            tar.add(os.path.join(STAGING, rel), arcname=os.path.join(prefix, rel))
+    def fixed_time(info):
+        info.mtime = epoch  # every member gets the source date, not the file's disk time
+        return info
+
+    # Write the gzip layer ourselves so its header timestamp is the source date too.
+    with open(out, "wb") as raw, gzip.GzipFile(filename="", mode="wb", fileobj=raw, mtime=epoch) as gz:
+        with tarfile.open(fileobj=gz, mode="w", format=tarfile.GNU_FORMAT) as tar:
+            for rel in list(files) + ["BUILD-INFO.json", "MANIFEST.json"]:
+                tar.add(os.path.join(STAGING, rel), arcname=os.path.join(prefix, rel), filter=fixed_time)
```

### After the fix

Full output: [results/2-builds-after-fix.txt](results/2-builds-after-fix.txt).

```
RESULT: DIFFERENT
  - member order differs: ...
  - content differs in 2 of 38 common members:
    kathavan-api-2.15.0/BUILD-INFO.json: JSON keys with different values: build_id
    kathavan-api-2.15.0/MANIFEST.json: same JSON data, different formatting
```

All three time differences are gone: the gzip header mtime, the file mtimes and `built_at`. The hashes still differ because of three causes I have not fixed yet:

- the random `build_id` (`uuid.uuid4()`)
- the file order (`collect_files()` returns a `set`, and its order changes with every run of Python)
- the key order in MANIFEST.json, which comes from the same `set`

Each of these is a small fix: drop or derive `build_id`, use `sorted(files)`, and use `json.dump(..., sort_keys=True)`. After those, line endings and file owner and permissions matter between Windows and Linux.

## 6. Explanation

<!-- TODO: rewrite this paragraph in your own words before submitting -->

The upload running on prod-api-01 is upload 2, the one built by the Linux CI server. I know because I compared the SHA-256 of every file in both uploads with the list Debasish made on the server. All 31 files of upload 2 have exactly the same fingerprint as on production. Upload 1 has 28 files with a different fingerprint and two files production doesn't have. The only extra file on the server is `.deployed`, which the deploy bot creates itself. Upload 1 also contains Lipsa's `local-overrides.json` with `"debug": true`, and that is why staging showed debug mode. Two builds of the same commit should be exactly the same so that one published SHA-256 proves what is running in production is what is in git. If every build gives a different hash, a checksum proves nothing, and a wrong or tampered file looks the same as a correct one.

---

## Commands to repeat this

```bash
# compare the two 2.14.0 uploads and check them against production (from the task kit folder)
python repo/tools/inspect_artifact.py --diff evidence/upload-1/kathavan-api-2.14.0.tar.gz evidence/upload-2/kathavan-api-2.14.0.tar.gz
python repo/tools/inspect_artifact.py evidence/upload-1/kathavan-api-2.14.0.tar.gz --against evidence/prod-api-01_release-2.14.0.sha256
python repo/tools/inspect_artifact.py evidence/upload-2/kathavan-api-2.14.0.tar.gz --against evidence/prod-api-01_release-2.14.0.sha256

# build twice and compare (copy each result outside the repo, because build.py packs everything in the folder)
python build.py && cp dist/kathavan-api-2.15.0.tar.gz ../build-1.tar.gz
python build.py && cp dist/kathavan-api-2.15.0.tar.gz ../build-2.tar.gz
python tools/inspect_artifact.py --diff ../build-1.tar.gz ../build-2.tar.gz
```

---

## About the project (original README)

Catalogue API and web player shell for the Kathavan audio app.

Standard library only. Python 3.9 or newer.

- Run locally: `cd src && python -m kathavan_api`, then open http://127.0.0.1:8000/healthz
- Run the tests: `python -m unittest discover -s tests -v`
- Build the release artefact: `python build.py` writes `dist/kathavan-api-<version>.tar.gz`
- Tools: `tools/inspect_artifact.py` (inspect, `--diff`, `--against`), `tools/verify_repro.py` (two builds in different folders), `tools/hash_dist.py` (artefact SHA-256, used by CI)

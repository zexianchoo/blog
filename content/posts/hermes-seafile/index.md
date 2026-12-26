---
title: "What a Seafile revision check can and can’t prevent"
date: 2026-11-29
lastmod: 2026-12-21
summary: "My Hermes adapter checks a file before replacing it and reads it back afterwards. There’s still a window where another editor can win or lose a write."
description: "A worked example of bounded filename search, optimistic conflict detection and ambiguous uploads through the Seafile API."
tags: ["Hermes", "Hermes Integrations", "Seafile", "Self-Hosting"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "Two pencils approach the same checklist from opposite directions."
---

I can read a Markdown file, check its revision, upload my changes, read them back byte for byte and **still lose somebody else’s edit**.

That sounds wrong until you put the other editor’s save in the gap between two HTTP requests. Here’s where that gap is in my [Hermes integration](/posts/hermes/) and what the checks on either side actually buy me.

## Finding the right file without reading every file

Suppose I’m helping out at a repair café. I ask Hermes to add an extension cord to the checklist. The café and filenames in this example are fictional.

`seafile_find_files` takes a filename substring and an optional starting directory. I use `casefold()` on both the query and the basename. A search for `repair` matches `Notes/Repair-cafe.md` but **not** `Repair/checklist.md`. In the second case I need to search for `checklist` or list the `Repair` directory.

The adapter walks the tree breadth first. Each request to Seafile lists just the direct children of one directory. I sort the returned paths and enqueue subdirectories, so a large subtree near the start of the alphabet doesn't consume the whole budget before I look at its siblings.

| Budget in my adapter | What happens at the boundary |
| --- | --- |
| 64 directory visits, starting at depth 0 | A nonempty queue at the end means the search is partial. |
| Maximum depth 12 | I can return files at depth 12. A directory I can’t descend into sets `partial`. |
| 100 results | Finding a 101st match marks the list incomplete. Long paths can exhaust the response budget earlier. |
| 20 seconds for the operation | A timeout during the directory walk returns the matches accumulated so far with `partial: true`. |

The distinction I care about most is between two *empty* arrays. An empty result with `partial: false` means the walk finished without finding the name. An empty result with `partial: true` means I should narrow the search before telling anyone to recreate a missing checklist. An upstream error such as a permission failure takes a separate error path.

## Binding the bytes to the revision

Once I’ve picked `Notes/Repair-cafe.md`, I need two things back from `read_file`: the bytes I’ll edit and the revision they belong to. Seafile gives me metadata separately from the download. If the file changes during the transfer I could pair yesterday’s bytes with today’s revision.

This is the read path, shortened to the checks that matter:

```python
revision, size = self._metadata(path, deadline)
data = self.client.download(seafile_path(path), deadline)
if len(data) != size or self._metadata(path, deadline) != (revision, size):
    raise StorageError("file_changed")
return revision, data
```

The metadata call verifies the library, file type and size, and returns the file’s `obj_id` as the revision. I cap the file at 16 KiB before decoding it. The limit is in bytes, so 16,384 Unicode characters won’t necessarily fit. For binary data the caller can request base64. The encoded JSON reply has its own size limit.

The second metadata read costs a round trip. Checking only the length would miss a change from `2 cables` to `3 cables`.

## Three places another editor can save

For readability I’ll call the revisions 7 and 8. In the API they’re opaque object IDs. I compare them for equality and never try to increment one.

{{< figure class="hermes-figure" src="integration-flow-f8cd4eea.svg" width="640" height="414" align="center" alt="The second save is based on an old revision. The newer file stays intact." caption="The edit has a reference point. A change made after the read makes the prepared edit stale." >}}

**Before my precondition check.** I read revision 7. Another editor removes a duplicate line and saves revision 8. My `update_file` call carries `expected_revision=7`. The adapter fetches current metadata, sees 8 and returns `conflict` without uploading. I need to read 8 and reapply the extension-cord edit to *those* contents. Swapping in the new ID while keeping my old bytes would resurrect the duplicate.

**Between the check and the upload.** Move the other save a few milliseconds later:

```text
Hermes adapter                         Seafile client
GET metadata → 7
compare 7 == expected_revision
                                       save edited checklist → 8
POST replacement based on 7 → 9
GET file → bytes and ID match 9
```

The replacement upload uses `replace=1`. The expected revision was checked in Python. It isn’t a condition on that POST. My readback can confirm revision 9 perfectly and never tell me that revision 8 existed. Closing that gap would require a conditional write enforced by storage, or coordination that every writer participates in.

**After the upload, before verification.** Another client saves before I finish reading back. The bytes or the returned object ID may now disagree with the upload response. I report `write_outcome_uncertain`. I can’t tell from the mismatch whether my write failed or succeeded and was immediately superseded.

## What serialising the socket actually buys me

My adapter uses a single `UnixStreamServer`. It finishes one request, including verification, before serving the next. In a test I connect two clients to the same socket and have them create `race.txt` with different contents. One succeeds. The second sees the occupied name and gets `conflict`.

That test covers two calls through **one adapter**. An editor in the Seafile UI doesn’t queue behind my socket. A second adapter process wouldn’t either. Serialisation also means a slow directory walk can hold up an unrelated read. That’s a real cost of keeping the implementation small.

## A timeout is a reason to read

I used a fake storage client to make two failures look identical from the uploader’s side. In both cases the POST times out. In one, the server has already committed the file.

| Simulated event | What I can verify | Result |
| --- | --- | --- |
| Timeout after a create commits | The exact requested path contains the intended bytes. | Return the observed revision and size. |
| Timeout before a create commits | The requested file can’t be read back. | `write_outcome_uncertain` |
| Server reports a different filename | The returned name doesn’t match the requested one. | `write_outcome_uncertain`, even if the server returned success. |

The assertion I like in the timeout test is the upload count: **two requests across two test cases**. Neither path sent a second POST. When the server supplies an upload ID I also compare it with the revision I read back. If the response was lost, matching bytes tell me the desired state exists, not which writer put it there.

For a shared checklist, that distinction changes the next step. On a conflict I can rebuild the proposed edit from the latest file. On an uncertain result I first look for the extension cord. It may already be on the list.

## Related work

- [Hermes Agent source and docs](https://github.com/NousResearch/hermes-agent)
- [Seafile source](https://github.com/haiwen/seafile)
- [Hermes integration series](/posts/hermes/)

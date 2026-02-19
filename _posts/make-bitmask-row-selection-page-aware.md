---
title: "Making bitmask row selection page aware"
date: 2026-02-17
---

A lot of hard work went into adaptive selection materialization for predicate pushdown at the end of the 2025 by https://github.com/hhhizzz et al in https://github.com/apache/arrow-rs/pull/8733. You can read more about it here: https://arrow.apache.org/blog/2025/12/11/parquet-late-materialization-deep-dive/. 

In short RLE selectors (Skip 100, read 150, skip 100) are not very efficient at reading dense data, leading to frequent switch between read and skip selectors(skip 1, read 1, ..., skip 1, read 1). 
The PR above introduces bitmask/boolean mask representation of the filter (01...01) that is much better for this situation.
However, we've encountered a problem. 
When loading the data from disk, ArrowReader knows about current selection and may skip whole pages if all page rows are skipped. When pages are skipped RLE selectors automatically skiped such pages. But a boolean mask doesn't. When a page is skipped, boolean mask has no knowledge of that and will try to read a skipped page, causing undefined behavior - reader tries to decode non-existent page.

MaskCursor code snippet:
```rust
/// Advance through the mask representation, producing the next chunk summary
pub fn next_mask_chunk(&mut self, batch_size: usize) -> Option<MaskChunk> {
    let (initial_skip, chunk_rows, selected_rows, mask_start, end_position) = {
        let mask = &self.mask;

        if self.position >= mask.len() {
            return None;
        }

        let start_position = self.position;
        let mut cursor = start_position;
        let mut initial_skip = 0;

        while cursor < mask.len() && !mask.value(cursor) { 
            initial_skip += 1; // <-- this will be important later
            cursor += 1;
        }

        let mask_start = cursor;
        let mut chunk_rows = 0;
        let mut selected_rows = 0;

        // Advance until enough rows have been selected to satisfy the batch size,
        // or until the mask is exhausted. This mirrors the behaviour of the legacy
        // `RowSelector` queue-based iteration.
        while cursor < mask.len() && selected_rows < batch_size {
            chunk_rows += 1;
            if mask.value(cursor) {
                selected_rows += 1;
            }
            cursor += 1;
        }

        (initial_skip, chunk_rows, selected_rows, mask_start, cursor)
    };

    self.position = end_position;

    Some(MaskChunk {
        initial_skip,
        chunk_rows,
        selected_rows,
        mask_start,
    })
}
```
To prevent this error, https://github.com/hhhizzz introduced a check to see if there are any skipped pages and force RLE selectors. This way we're losing performance on all operations with dense selection and skipped pages by not using bitmask selection.

Question: How to make bitmask row selection understand pages to capture this performance optimization for situations with skipped pages?

# Introduction

I am a software engineer working on database systems looking to work on complex and interesting problems.

I chose to work on this issue because I wanted to learn more about Parquet and ArrowReader to have a foundation before trying to implement new Parquet encodings.

I started my work on tracing back where skipped pages check is called.

I found it in the new PushDecoder state machine where we go through stages of reading a Parquet RowGroup.

I found that check is happening in StartData state.

A short chart of the state machine.
```
flowchart TD
    Start --> HaveFilters{Have filters?}

    HaveFilters -- Yes --> Filters
    HaveFilters -- No --> StartData

    Filters --> WaitingOnFilterData
    WaitingOnFilterData --> NeedMoreFilterData{Need more data?}

    NeedMoreFilterData -- Yes --> WaitingOnFilterData
    NeedMoreFilterData -- No --> HaveFilters

    StartData --> WaitingOnData
    WaitingOnData --> NeedMoreData{Need more data?}

    NeedMoreData -- Yes --> WaitingOnData
    NeedMoreData -- No --> Finished
```

To add page awareness I get the page offsets from the first column in the RowGroup and made MaskCursor stop at every page in next_mask_chunk.

Around this time a bug https://github.com/apache/arrow-rs/issues/9239 was found at Influx where during filter pushdown selection would materialize as boolean mask despite force selectors check for any skipped pages. A reproducible test was added to the project and I hurried to check if my page awareness solution would solve the issue.

It didn't.

I was looking for fault and realized two problems. 
1) There was another place where data was read with selectors and the previous check was not there.
2) Parquet format was more complicated than I thought and different columns within a row group can have different page offsets due to their type and encoding.

First problem was relatively easy to fix, I found that the other time we read data from disk happened during WaitingOnFilterData stage, where we've loaded all the data from disk and want to read it into arrow. Since there could already have been a previous selector at this point, loaded data could have had pages skipped. All I had to do was to add another check for skipped pages and the bug was fixed. https://github.com/apache/arrow-rs/pull/9301

Second issue needed more research. It's interesting how I wanted to learn more about Parquet and started working on an issue without first reading the Parquet docs. https://parquet.apache.org/docs/ After reading and some sleepless nights thinking about this issue I came up with an idea. Now instead of using the offsets from one page we'd use the page offsets from every col in projection(that we load from disk). This will stop us from accidentally starting to read a skipped page. Once we encounter a skipped page and start reading the next MaskChunk with MaskCursor it will be covered by the initial skip I mentioned in the code snippet above. It will also coalesce skipped pages, because we don't start checking for a closest page offset until we are done with the initial skip and hit a 1 in the mask.
Loaded pages would however incur overhead from having to stop at each page offset.

A few weeks later, I came up with another idea. Instead of stopping at each page offset why not only stop at only the skipped page offsets. By doing so we get all the benefits from the previous method, but this time we also coalesce the loaded pages too. A win-win!

I wish I kept benchmarking after each iteration or improvement to make a show improvement between the steps, but overall the goal was to enable the bitmask support that https://github.com/hhhizzz developed. You can see the improvements here:
table
```
```


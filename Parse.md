### Parsing

```
ParseSubtitleList(string[] subtitleLines, SubtitleTimeFormat subtitleTimeFormat = null)
```
```
ParseSubtitleListUnsafe(string[] subtitleLines, SubtitleTimeFormat subtitleTimeFormat = null))
```

Returns list of SubtitleBlocks (List<SubtitleBlock>)

* subtitleLines: Subtitle file's content by lines.
* subtitleTimeFormat: String format to parse ``StartTime`` and ``EndTime``

### Trimmed result

```
TrimmedLineIndexList
```
Returns line list of content that are trimmed.

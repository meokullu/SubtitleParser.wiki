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
S_trimmedLineIndexList
```

Returns line list of content that are trimmed.


### SubtitleTimeFormat
```

        public class SubtitleTimeFormat
        {
            public int StartTimeOffset = 0;

            public int StartTimeLenght = 12;

            public int EndTimeOffset = 17;

            public int EndTimeLenght = 12;

            public string TimeStringFormat = @"hh\:mm\:ss\,fff";
        }
```

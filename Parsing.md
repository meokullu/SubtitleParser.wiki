```
ParseSubtitleList(string[] subtitleLines, SubtitleTimeFormat subtitleTimeFormat = null)
```
```
ParseSubtitleListUnsafe(string[] subtitleLines, SubtitleTimeFormat subtitleTimeFormat = null))
```

Returns list of SubtitleBlocks (List<SubtitleBlock>)

* subtitleLines: Subtitle file's content by lines.
* subtitleTimeFormat: String format to parse ``StartTime`` and ``EndTime``

```
S_trimmedLineIndexList
```

Returns line list of content that are trimmed.

``
 public class SubtitleTimeFormat
        {
            /// <summary>
            /// Index of start time on string.
            /// </summary>
            public int StartTimeOffset = 0;

            /// <summary>
            /// Length of start time on string.
            /// </summary>
            public int StartTimeLenght = 12;

            /// <summary>
            /// Index of end time on string.
            /// </summary>
            public int EndTimeOffset = 17;

            /// <summary>
            /// Length of end time on string.
            /// </summary>
            public int EndTimeLenght = 12;

            /// <summary>
            /// String format of time.
            /// </summary>
            public string TimeStringFormat = @"hh\:mm\:ss\,fff";
        }
``

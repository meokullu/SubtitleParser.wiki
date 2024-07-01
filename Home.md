Welcome to the SubtitleParser wiki!

![SubtitleParser](https://github.com/meokullu/SubtitleParser/blob/master/SubtitleParser/Resources/icon.png)

Example usage
```
string[] readResult = GetTextByLines(filePath);
```
Reading content.

```
List<SubtitleBlock> subtitleBlockList = ParseSubtitleList(readResult);
```
Parsing content into SubtitleBlocks.

```
foreach (SubtitleBlock subtitleBlock in subtitleBlockList)
{
     Console.WriteLine(subtitleBlock);
     //Debug.WriteLine(subtitleBlock);
}
```
Printing SubtitleBlocks.

#### Read Content
* [See](https://github.com/meokullu/SubtitleParser/wiki/2.-Read-Content)

#### Trim
* [See](https://github.com/meokullu/SubtitleParser/wiki/3.-Trim)

#### SubtitleBlock
* [See](https://github.com/meokullu/SubtitleParser/wiki/4.-SubtitleBlock)

#### SubtitleTimeFormat
* [See](https://github.com/meokullu/SubtitleParser/wiki/5.-SubtitleTimeFormat)

#### Parse
* [See](https://github.com/meokullu/SubtitleParser/wiki/6.-Parse)

# Syntaxer Protocol

## Completion
### Request
_Sample:_
```txt
-client:25780
-op:completion
-script:C:\Users\oleg.shilo\AppData\Local\Temp\Roslyn.Intellisense\sources\5beb71c9-5458-4320-bac7-47205edfde36.cs
-pos:626
-rich
```
### Response
_Sample:_
```txt
-client:25780
-op:completion
-script:C:\Users\oleg.shilo\AppData\Local\Temp\Roslyn.Intellisense\sources\5beb71c9-5458-4320-bac7-47205edfde36.cs
-pos:626
-rich
```


## Resolve Symbol

### Request
_Sample:_
```txt
-client:25780
-op:memberinfo
-script:C:\Users\oleg.shilo\AppData\Local\Temp\Roslyn.Intellisense\sources\17af7d9b-a54c-46d6-ace2-19e0fa3e3abb.cs
-pos:630
-rich
-collapseOverloads
```

### Response
_Format_
```
"{MemberStartPosition}\n" +
"{Info}"
```
_Sample:_
```txt
631
Method: void Console.WriteLine(string value) (+ 18 overloads)${r}${n}Writes the specified string value, followed by the current line terminator, to the standard output stream.${r}${n}${r}${n}value: The value to write.${r}${n}${r}${n}Exceptions: ${r}${n}  System.IO.IOException
```

## Find definition
### Request
_Sample:_
```txt
-client:25780
-op:resolve
-script:C:\Users\oleg.shilo\AppData\Local\Temp\Roslyn.Intellisense\sources\bad30c0b-fae5-463d-9b9f-1bc7f399885a.cs
-pos:627
-rich
```
### Response
_Format_
```
"{BeginColumn}\n" +
"{BeginLine}\n" +
"{EndLine}\n" +
"{FileName}\n" +
"{Hint}\n" +
"{IsEmpty}"
```

_Sample:_
```txt
0
635
635
C:\Users\oleg.shilo\AppData\Local\Temp\Roslyn.Intellisense\ReflctedTypes\System.Console.-1344442983.r.cs

False
```

## Find references

References:
-client:25780
-op:references
-script:C:\Users\oleg.shilo\AppData\Local\Temp\Roslyn.Intellisense\sources\18357e2d-bcb4-4b33-964a-f84c11af0486.cs
-pos:627
-rich
---
C:\Users\oleg.shilo\Documents\C# Scripts\New Script11\New Script11.cs(21,17): WriteLine(new CultureInfo("cs").DisplayName);
C:\Users\oleg.shilo\Documents\C# Scripts\New Script11\New Script11.cs(22,17): WriteLine($"Hello from - {Process.GetCurrentProcess().Id}");
C:\Users\oleg.shilo\Documents\C# Scripts\New Script11\New Script11.cs(23,17): WriteLine($"{System.Reflection.Assembly.GetEntryAssembly().Location}");
C:\Users\oleg.shilo\Documents\C# Scripts\New Script11\New Script11.cs(32,17): WriteLine("test!! 33333333");

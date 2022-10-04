## TextIterator.cs

**{bool} iterateOnChange**  
Whether or not to automatically start iterating through the text whenever the Text Mesh Pro component's value changes.  
  
**{bool} skipSpaces**  
Whether or not to skip ahead to the next visible symbol whenever the current character is a space.  
  
**{bool} fadeInCharacters**  
Whether or not to fade the characters from transparent to opaque during iteration.  
  
**{bool} useOffset [Overwrites fromPosition]**  
Whether or not to interpolate the character position from an offset  
  
**{Vector3} offset**  
The offset that will be used if _useOffset_ is true.  
  
**{bool} fromPosition**  
Whether or not to interpolate the characters from an absolute position  
  
**{Transform} sourcePosition**  
The position that will be used if _fromPosition_ is true  
  
**{float) secondsPerCharacter**  
The amount of time that will be spent on each character during iteration
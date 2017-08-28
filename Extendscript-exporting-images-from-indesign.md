A graphic has three functions that allow for exporting of the image
This

     BackgroundTask asynchronousExportFile (format: varies, to: File[, showingOptions: bool=false][, using: PDFExportPreset][, versionComments: string][, forceSave: bool=false])
and

     void exportFile (format: varies, to: File[, showingOptions: bool=false][, using: PDFExportPreset][, versionComments: string][, forceSave: bool=false])
and

     Array of string exportForWeb (to: File)


exportForWeb returns null and there is a lack of documentation or knowledge online of how this function works. 
Same goes for asynchronousExportFile. However someone has reported that it is does work. I wonder if versioning is an issue here?(TBD).


Further Investigations Required for both asynchronousExportFile and exportForWeb:[https://forums.adobe.com/thread/1086532](https://forums.adobe.com/thread/1086532)
Create PDF From Multiple Image files

```
   // For Creating a PDF from multiple image
   // paths is a list of paths, example List<String> allSelectedFilePath.
   // outputDirPath is output path with filename, example /user/android/download/ABC.pdf
   // Optional params maxWidth : default set to 360, maxHeight : default set to 360, needImageCompressor : default set to true.
  
 CreatePDFFromMultipleImageResponse response  = PdfMerger.createPDFFromMultipleImage(paths: filesPath, outputDirPath: outputDirPath);
 
  if(response.status == "success") {
   //response.response for output path in String
  //response.message for success message  in String
  }
```
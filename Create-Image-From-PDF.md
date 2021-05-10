# Create Image From PDF


      MergeMultiplePDFResponse response  = await PdfMerger.mergeMultiplePDF(paths: filesPath, outputDirPath: outputDirPath);

 if(response.status == "success") {
       //Success
  }


paths -> PDF Document path.
outputDirPath -> Directory path plus file name. See example to know more

<br />
Parameter
<br />
maxWidth, maxHeight, createOneImage or multiple by true false


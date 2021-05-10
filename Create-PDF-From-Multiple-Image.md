# Create PDF From Multiple Image files


      CreatePDFFromMultipleImageResponse response  = await PdfMerger.createPDFFromMultipleImage(
          paths: filesPath, outputDirPath: outputDirPath);

if(response.status == "success") {
   // Get success
 }

filePath -> List<String> file path.
outputDirPath -> Directory path plus file name.
See example to know more

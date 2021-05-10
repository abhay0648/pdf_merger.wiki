# Create PDF From Multiple Image files


      CreatePDFFromMultipleImageResponse response  = await PdfMerger.createPDFFromMultipleImage(
          paths: filesPath, outputDirPath: outputDirPath);

if(response.status == "success") {
   // Get success
 }


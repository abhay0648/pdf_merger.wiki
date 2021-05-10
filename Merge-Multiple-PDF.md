# Merge Multiple PDF files


 
      MergeMultiplePDFResponse response  = await PdfMerger.mergeMultiplePDF(paths: filesPath, outputDirPath: outputDirPath);

      if(response.status == "success") {
       // Get success
      }


filePath -> List<String> file path.
outputDirPath -> Directory path plus file name.
See example to know more

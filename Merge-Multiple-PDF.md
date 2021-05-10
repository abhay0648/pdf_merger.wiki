# Merge Multiple PDF files


  Future<void> mergeMultiplePDF(outputDirPath) async {
    // Platform messages may fail, so we use a try/catch PlatformException.
    try {
      // Get response either success or error
      MergeMultiplePDFResponse response  = await PdfMerger.mergeMultiplePDF(paths: filesPath, outputDirPath: outputDirPath);


      if(response.status == "success") {
       // Get success
      }

      print(response.status);

    } on PlatformException {
      print('Failed to get platform version.');
    }
  }

filePath -> List<String> file path.
outputDirPath -> Directory path plus file name.
See example to know more

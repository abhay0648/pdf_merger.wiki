
With Flutter:

```
 $ flutter pub add pdf_merger
```

This will add a line like this to your package's pubspec.yaml (and run an implicit dart pub get):

```
dependencies:
  pdf_merger: ^0.0.4
```

Import it

```
import 'package:pdf_merger/pdf_merger.dart';
```

For Android

Add  these lines in your progaurd

```
//required to prevent errors from the spongycastle libraries
-keep class org.spongycastle.** { *; }
-dontwarn org.spongycastle.**
```

For IOS

All set 


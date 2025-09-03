# font_awesome_flutter_issue_281

A tiny Flutter app to reproduce https://github.com/fluttercommunity/font_awesome_flutter/issues/281.

## Steps to reproduce the issue

Run `flutter pub get` and then `flutter test`.

<details>
<summary>Expected exception: The asset does not exist or has empty data.</summary>

```console
➜  font_awesome_flutter_issue_281 git:(main) ✗ flutter test 
00:00 +0: Counter increments smoke test                                                                                                                                                                                                           
══╡ EXCEPTION CAUGHT BY FLUTTER TEST FRAMEWORK ╞════════════════════════════════════════════════════
The following assertion was thrown while running async test code:
Unable to load asset:
"packages/font_awesome_flutter/lib/fonts/Font%20Awesome%207%20Brands-Regular-400.otf".
The asset does not exist or has empty data.

When the exception was thrown, this was the stack:
#0      PlatformAssetBundle.load (package:flutter/src/services/asset_bundle.dart:340:7)
#1      loadFont (package:golden_screenshot/src/font_loader.dart:76:41)
#2      loadAppFonts (package:golden_screenshot/src/font_loader.dart:51:28)
<asynchronous suspension>
<asynchronous suspension>
#4      main.<anonymous closure> (file:///home/ahann/Documents/GitHub/font_awesome_flutter_issue_281/test/widget_test.dart:19:5)
<asynchronous suspension>
#5      testWidgets.<anonymous closure>.<anonymous closure> (package:flutter_test/src/widget_tester.dart:192:15)
<asynchronous suspension>
#6      TestWidgetsFlutterBinding._runTestBody (package:flutter_test/src/binding.dart:1059:5)
<asynchronous suspension>
<asynchronous suspension>
(elided 2 frames from dart:async and package:stack_trace)

The exception was caught asynchronously.
════════════════════════════════════════════════════════════════════════════════════════════════════
00:00 +0 -1: Counter increments smoke test [E]                                                                                                                                                                                                    
  Test failed. See exception logs above.
  The test description was: Counter increments smoke test
  

To run this test again: /home/ahann/Documents/Sources/flutter/bin/cache/dart-sdk/bin/dart test /home/ahann/Documents/GitHub/font_awesome_flutter_issue_281/test/widget_test.dart -p vm --plain-name 'Counter increments smoke test'
00:00 +0 -1: Some tests failed.                                                                                                                                                                                                                   
➜  font_awesome_flutter_issue_281 git:(main) ✗ 
```
</details>

# Coverage

Here are a few examples of some code coverage data that we have at our disposal, it is all based on the source file `BrowserUtils.js` :

(Bolded line numbers are unique for the given comparison, bolded italicized line numbers are unique across all tests).

## Tests showing completely different lines covered:
Test 1: [chrome://mochitests/content/browser/toolkit/mozapps/extensions/test/browser/test-window/browser_CTP_plugins.js](https://dxr.mozilla.org/mozilla-central/source/toolkit/modules/BrowserUtils.jsm#93-94,193,196,205-209,241,248)  
Lines Covered: **93-94, _193_, 196, 205-209, 241, 248**

Test 2: [chrome://mochitests/content/browser/browser/components/places/tests/browser/browser_435851_copy_query.js](https://dxr.mozilla.org/mozilla-central/source/toolkit/modules/BrowserUtils.jsm#240,246)  
Lines Covered: **240, 246**  

## Tests showing overlapping lines:
Test 1: [chrome://mochitests/content/browser/browser/base/content/test/referrer/browser_referrer_middle_click.js](https://dxr.mozilla.org/mozilla-central/source/toolkit/modules/BrowserUtils.jsm#63-66,68-70,72-73,81,83,92-94,220-221,223-226,229-232,240-241,246,248)  
Lines Covered: 64, 65, 69, 224, 225, 230, 63, 66, 68, 70, 72, 73, 81, 83, 92, 93, 94, 220, 221, 223, 226, 229, 231, 232, 240, 241, 246, 248  

Test 2: [chrome://mochitests/content/browser/browser/base/content/test/referrer/browser_referrer_simple_click.js ](https://dxr.mozilla.org/mozilla-central/source/toolkit/modules/BrowserUtils.jsm#63-66,68-70,72-73,81,83,92-94,157-159,184,220-221,223-226,229-232,240-241,246,248)  
Lines Covered: 64, 65, 69, **158**, 224, 225, 230, 63, 66, 68, 70, 72, 73, 81, 83, 92, 93, 94, **157**, **159**, 184, 220, 221, 223, 226, 229, 231, 232, 240, 241, 246, 248

## Tests showing identical lines:
Test 1: [chrome://mochitests/content/browser/browser/components/places/tests/browser/browser_416459_cut.js](https://dxr.mozilla.org/mozilla-central/source/toolkit/modules/BrowserUtils.jsm#241,248)  

Test 2: [chrome://mochitests/content/browser/browser/components/places/tests/browser/browser_435851_copy_query.js](https://dxr.mozilla.org/mozilla-central/source/toolkit/modules/BrowserUtils.jsm#241,248)

Lines Covered: 241, 248
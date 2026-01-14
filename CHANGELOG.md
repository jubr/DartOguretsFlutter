2.0.1 ~ jubr
=====
- chore(deps): update ogurets to ^4.0.7 @ github.com:jubr/DartOgurets
- feat(driver): suppress noisy timeout warnings
- flutter_ogurets.dart: add quick reconnect() to external-app
- chore(deps): update logging to ^1.0.0 for daily_flutter compatibility
- chore(deps): update image to ^4.1.7 for flutter_flavorizr compatibility
- fix(web): update regex to parse Chrome VM Service URL correctly
- fix(null-safety): add null check for scenario.name in screenshot filename

2.0.0
=====
- move to nullsafe thanks to @nightscape

1.2.7
====
- fixes some issues introduced from the previous build

1.2.6
=====
- updated method of adding in flutter extra run parameters as the command line library was chopping them off (tobindh@github.com)

1.2.5
=====
- documentation

1.2.4
=====
- last minute discovery that flutter driver sdk depends on lower version of image lib

1.2.3
=====
- Support for screen snapshotting
- doesn't reset the app on first run

1.2.2
=====
More robust detection of failures. Added OGURETS_FLUTTER_START_TIMEOUT.

1.2.1
=====
Added in support for additional parameters for flutter build runs (flavours, device ids and
generic additional parameters).

1.1.2
=======
Added in override support for which file to actually run

1.1.1
=======

This is the first release of `ogurets_flutter`. As per documentation.

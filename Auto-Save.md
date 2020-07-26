### This is an extension feature.

Runnable provides a simple way to restore code from the previous Compile session, in the case of an unintended exit from the session.

We use the [onChanged property](https://api.flutter.dev/flutter/material/TextField/onChanged.html) of the [TextFormField class](https://api.flutter.dev/flutter/material/TextFormField-class.html) to check the text whenever the user makes a change and [store it](https://flutter.dev/docs/cookbook/persistence/key-value) in the app files.

Packages used:

> [shared_preferences](https://pub.dev/packages/shared_preferences)
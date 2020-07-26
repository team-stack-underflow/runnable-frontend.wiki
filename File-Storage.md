### This is a core feature.

Runnable allows users to save and load code files from their mobile device storage, provided that storage access is approved by the user.

We use the [standard Flutter method](https://flutter.dev/docs/cookbook/persistence/reading-writing-files) to create a directory to save files made by the app. Alternatively, we use a file picker to allow the user to specify a directory of their choice, and we remember this choice by [storing it](https://flutter.dev/docs/cookbook/persistence/key-value) in the app files.

Packages used:

> [path_provider](https://pub.dev/packages/path_provider)

> [shared_preferences](https://pub.dev/packages/shared_preferences)

> [file_picker](https://pub.dev/packages/file_picker)

> [permission_handler](https://pub.dev/packages/permission_handler)
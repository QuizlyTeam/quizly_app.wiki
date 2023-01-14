There will be some technical info about created pages.

## BetweenPage
#### Extends
 [StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html) <br />
#### Implementation
 [quizly_app](https://github.com/QuizlyTeam/quizly_app)/[lib](https://github.com/QuizlyTeam/quizly_app/tree/master/lib)/[pages](https://github.com/QuizlyTeam/quizly_app/tree/master/lib/pages)/between_page.dart <br />
|Properties|
|:---------|
|**socket** → [socket_io_client.Socket](https://pub.dev/packages/socket_io_client) <br /> ***final*** Socket with which a player connects after choosing game options.|
|**category** → [String](https://api.flutter.dev/flutter/dart-core/String-class.html) <br /> ***final*** Chosen by user category.|
|**tags** → [List](https://api.flutter.dev/flutter/dart-core/List-class.html)<[String](https://api.flutter.dev/flutter/dart-core/String-class.html)> <br /> ***final*** Chosen by user tags.|
|**maxPlayers** → [int](https://api.flutter.dev/flutter/dart-core/int-class.html) <br /> ***final*** Maximal number of players in the game.|
|**numOfQuestions** → [int](https://api.flutter.dev/flutter/dart-core/int-class.html) <br /> ***final*** Chosen by player length in quiz.|
|**difficulty** → [String](https://api.flutter.dev/flutter/dart-core/String-class.html) <br /> ***final*** Questions' difficulty chosen by user.|
|**roomID** → [String](https://api.flutter.dev/flutter/dart-core/String-class.html) <br /> ***final*** ID of the room user wants to join.|
|**uID** → [String](https://api.flutter.dev/flutter/dart-core/String-class.html) <br /> ***final*** Database's user ID.|
|**nick** → [String](https://api.flutter.dev/flutter/dart-core/String-class.html) <br /> ***final*** User's nickname.|
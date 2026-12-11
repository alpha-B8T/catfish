CATEGORY QUEST — starter web game

1. Unzip this folder and double-click index.html to play locally.
2. Edit questions.js in VS Code to change answers, aliases, clues and descriptions. Duplicate a game object and give it a unique id and date to add a new game. A date in the future will unlock on that local date (if an earlier game exists). The newest available game is the default, and older games are selectable in the archive.
3. To publish on GitHub Pages, put index.html and questions.js in the root of a repository, then enable Pages from Settings > Pages (deploy from branch, main, root).

This is an independent prototype, not a copy of Catfishing's source or exact design. Includes one 10-question sample set. The sample game is available even if your local date precedes its date. Guesses are normalized, explicit aliases are accepted, and close spelling matches can be confirmed; a player can self-award half credit for a wrong guess. Browser storage is local to the current site and browser. Public static question data contains the answers and can be inspected in source; for competitive play, move validation to a server. No analytics, accounts or global scores are included.

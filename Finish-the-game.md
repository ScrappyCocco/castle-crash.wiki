# Result Manager

## Logic

The GameManager has a ResultManagerComponent that every N seconds check if there's any other CastleDestructibleComponent available, if not all the castle has been destroyed and the game is finished, leading to the "finish" page.

## Considerations

It's mentioned multiple times across the documentation: the game is not balanced to be finished, it would take too much time to destroy every piece of the castle, specially alone.

It could theoretically be changed so you need to destroy only X pieces or a particular piece hidden somewhere in the middle of the castle, for example:"Destroy all the 5 towers", but it wasn't the goal of the project.
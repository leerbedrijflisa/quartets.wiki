Iteration 7
-----------

* You are done playing when either of the following is true:
  * You don't have any cards left.
  * All the cards you have left are part of a quartet.
* Statistics will be stored in a separate table in the database
  * The table will be called `RequestCardStats`. 
  * We'll add a row each time the player requests a card.
  * The table has the following fields:
    * `timestamp`
    * `timeBeforeTap`: the time in milliseconds between the moment the `RequestCardView` opens and the moment the player taps a card. (`int`)
    * `cardIndex`: the number of cards that have been shown before the player tapped a card plus one. (`int`)
    * `delaySetting`: the delay in milliseconds between showing two cards, as set at the start of the game. Note that for now, the supervisor can't set this yet, so it always has the default setting; we store it for future use. (`int`)
* You can access the statistics page through a hidden button on the `HandEditorView`.
* The statistics page shows the raw data from the `RequestCardStats` table. We'll just take a photograph and process it manually, because we don't have access to the iPads after the pilot.
* We'll change some of the names of the views, because right now they are rubbish.
  * `CardEnlargeView` -> `HandEditorView`
  * `StartView` (new, the old one is obsolete)
  * `LockView` -> `IdleView`
  * `GiveCardView` -> `HandOverView`
  * `AskCardView` -> `RequestView`
  * `YesNoView` -> `ConfirmationView`
  * `EndView` -> `EmptyHandView`
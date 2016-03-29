8Iteration 8
-----------

* You can scan cards using the barcode on the back of a card to edit your hand or handover a card. 
* We will be using barcodes instead of qr-codes because these are much faster. 
* A barcode must be black on white. 
* A barcode is contains the following values:
  * `Deck`: the indentifier that each set of cards has.
  * `Category`: the indentifier of the category.
  * `Card`: the indentifier of the card.
* The value a barcode returns looks similar to this `010101`. This would be the first card, from the first catefory in the first deck of cards.

***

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
    * `timeBeforeTap`: the time in milliseconds between the moment the `RequestView` opens and the moment the player taps a card. (`int`)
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
# Handling of deleting and locking cards, decks and users

## Deletion of a Card:

```
In case of deleting a card, the card needs to be removed from the deck.
We also need to go through all of the UserCardInfo entries to delete every occurrence of that card.
Everyone who has a reference on this Card will be noticed via Mail.
```

## Deletion of a Deck:

```
When a whole deck gets deleted the Deck itself will cease to exist in the Database and all cards
contained in the deck will get deleted.
References to the deck will also get removed immediately from the table that links users and their
favorite decks.
Everyone who has a reference on this Deck will be noticed via Mail.
```

## Deletion of a User:

```
If a user decides to delete his account all of his decks will get deleted.
```

## Locking decks:

```
In case of a deck getting locked the deck will still be contained in the database and users that
favorited that deck will see the deck under their other favorite decks, but are not able to access
the deck. They can only remove it from their favorites.
The creator of the deck will only be able to delete the deck, but he can’t edit or access.
Everyone who has a reference on this Deck will be noticed via Mail.
```
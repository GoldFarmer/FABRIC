# Duplicate item handling

Equipment-EX saves a complete `ItemID` for each outfit part. FABRIC uses that identity for Backpack and storage presentation. Wardrobe and Virtual Atelier cards use the item record (`TweakDBID`) instead.

## What the marker count means

On Backpack and storage cards, the number beside the FABRIC marker is the number of distinct saved outfits that reference that exact item instance. On Wardrobe and Virtual Atelier cards, it is the number of distinct saved outfits that reference the same item record.

- If one saved outfit uses one owned copy, that copy shows `1`; other copies only show a marker if they are also referenced.
- A Virtual Atelier card shows the aggregate count for its matching item record.
- An outfit contributes at most one to the count for a particular exact item or item record.

The tooltip lists those distinct outfit names alphabetically.

## What happens with duplicate instances

Two items can look identical and resolve to the same game record while still being separate runtime or inventory instances. In Backpack and storage, FABRIC only marks the specific complete `ItemID` saved in an outfit. In the Wardrobe, same-record copies share the association.

Virtual Atelier remains record-based by design: its catalog card shows the marker and outfit names when any owned instance of that record is referenced. WEAVE-restored references can also be record-derived, so their Virtual Atelier presentation remains compatible.

WEAVE sync can reconstruct outfit ItemIDs from records, so an exact Inventory match is not guaranteed after sync. A Wardrobe or Virtual Atelier marker indicates that the item record has at least one outfit association.

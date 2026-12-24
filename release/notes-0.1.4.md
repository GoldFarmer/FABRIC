# FABRIC 0.1.4

- Fixed missing outfit markers and tooltip associations in the Wardrobe when item instance IDs change, including after WEAVE outfit synchronization.
- Wardrobe associations now match clothing records; copies of the same record share markers and outfit lists. Virtual Atelier remains record-based.
- Backpack and stash continue to use exact item IDs. WEAVE can reconstruct outfit IDs during sync, so an owned item may not match an outfit reference there after synchronization.
- WEAVE outfit membership changes are reflected at FABRIC's next supported cache rebuild; immediate post-sync refresh is not guaranteed.

---
title: Unlocking
nav_order: 80
parent: Items & Related Entities
permalink: /items/unlocking/
---

# Item Unlocking

Solving a item may "unlock" access to another item.

The unlocking rules are stored in the `item_unlocking_rules` and are made of an "unlocking item", an "unlocked item", and a score. One such rule means that if a score at least equal to the given score is obtained on the "unlocking item", access is granted to the "unlocked item". If there are several rules for the same "unlocked item", the item is unlocked as long as at least one rule is valid. There is no rule combination.

## Access granted

Unlocking an item consists in giving the user or team the "can_view:content" permission on it. The `origin` of this granted permission is "unlocking" and the `source_group_id` is the user or team.

## When unlocks are granted

When a grading report is saved, the backend updates the graded item's result and immediately grants the unlocks whose unlocking item is that graded item. Those unlocked items are usable as soon as the save-grade response returns. The response lists those direct unlocks.

If the new score also validates a chapter or a skill that itself unlocks other items, those ancestor unlocks are granted later, when [result propagation]({{ site.baseurl }}{% link algorea/items/attempts.md %}) runs. The participant receives that access when propagation grants it.

A later grading report can overwrite the score of the same answer. If the result score falls, already granted unlocks stay. See [Attempts, Results, Propagation]({{ site.baseurl }}{% link algorea/items/attempts.md %}).

## Announcing unlocks

Newly granted unlocks are announced to the participant. For a team, the announcement goes to the team's current members.

The save-grade caller can say that it already shows the direct unlocks. In that case the submitter is skipped for those direct unlocks. Other team members still receive the announcement. Unlocks granted later by propagation are announced when they are granted.

The frontend opens the "Unlocked content" dialog when the unlock comes from the page the participant is on, and shows a notification when the unlock comes from another page.

## Modifying these rules

In order to modify such an unlocking rule, the user needs `can_grant_view >= content` and `can_edit: all` on the **unlocked** item.

When creating a rule (or decreasing the required score), the new rule applies immediately to already existing scores. However, if the rule is removed (or required score increased), the former unlocks stay. There should be a service for the user to "reset" these, this service clears all the unlocks of this item and recompute them.

## FAQ / Remarks

### Team unlocking

If a team unlocks the access to an item, the permission granted is done to the team itself, not its member (<> what was done on AlgoreaPlaform). As a consequence, a member leaving a team may lose access to this content, and a member joining the team after the unlock may gain access. It insures that all team members have the same access to content during a contest.

## Possible future evolutions

### Granted permission bypassing
(result of discussions between DLe and Mathias on 11/12/2019)

The fact that you just need some permissions on the destination item to create an unlock rule means you could set that everybody unlocking the a public common item unlock your content, which means that you end up giving an `can_view:content` to everybody while you would not be allowed to do so directly. Even if you need a path to this item to see it, it might be used to abuse users.

Random thoughts about this problem:
- If you can see a content (public or shared with one of your group), anyone with `can_edit:children` on it can already add any item to it without your consent.
- Just saying that every unlocking rule is in the contest of a group does not really work: You could share a full chapter with a group. If there is, within this chapter, one item unlocking another one, you do not know in advance the group that the full chapter will be shared with and you cannot given the manager of the group the right to edit the unlocking rule for this specific item of the chapter. You want to shit the chapter as a whole.
- We may enforce restriction on the source item as well. As anybody with `can_edit:children` can put items directly under the source item anyway, we can consider that having this perm is not more powerful as unlock, so requiring this perm on the source.
- We may restrict the definition on unlocking rules only between siblings, which seems to be the main usage of it.
- We may only unlock destination item from which we already see one of the parents, but it seems to be quite complicated to implement while getting `can_view:content` on an item could unlock children of the items.

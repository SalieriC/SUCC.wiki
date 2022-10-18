# Customising conditions
SUCC offers a way to change conditions based on a json configured by the user. Please note that this is a temporary solution until we had time to create a proper UI. It is meant for experienced users who are familiar with the way SUCC works and how to build json files. If you want to try it out for yourself, there are two ways to customise the conditions: Cosmetic and deep.  

## Cosmetic changes
Cosmetic changes means the looks of the conditions, you can only customise the icons here. Below is a template for you to configure:
```json
{
    "shaken": "modules/succ/assets/icons/0-shaken.svg",
    "incapacitated": "modules/succ/assets/icons/3-incapacitated.svg",
    "aiming": "modules/succ/assets/icons/1-aiming.svg",
    "berserk": "modules/succ/assets/icons/1-berserking.svg",
    "defending": "modules/succ/assets/icons/1-defending.svg",
    "flying": "modules/succ/assets/icons/1-flying.svg",
    "holding": "modules/succ/assets/icons/1-holding.svg",
    "bound": "modules/succ/assets/icons/2b-bound.svg",
    "entangled": "modules/succ/assets/icons/2b-entangled.svg",
    "frightened": "modules/succ/assets/icons/2c-frightened.svg",
    "distracted": "modules/succ/assets/icons/2-distracted.svg",
    "encumbered": "modules/succ/assets/icons/2-encumbered.svg",
    "prone": "modules/succ/assets/icons/2-prone.svg",
    "stunned": "modules/succ/assets/icons/2-stunned.svg",
    "vulnerable": "modules/succ/assets/icons/2-vulnerable.svg",
    "the-drop": "modules/succ/assets/icons/2-the_drop.svg",
    "bleeding-out": "modules/succ/assets/icons/3-bleeding_out.svg",
    "diseased": "modules/succ/assets/icons/3-diseased.svg",
    "heart-attack": "modules/succ/assets/icons/3-heart_attack.svg",
    "on-fire": "modules/succ/assets/icons/3-on_fire.svg",
    "poisoned": "modules/succ/assets/icons/3-poisoned.svg",
    "cover-shield": "modules/succ/assets/icons/4-shield.svg",
    "cover": "modules/succ/assets/icons/4-cover.svg",
    "reach": "modules/succ/assets/icons/5-reach.svg",
    "torch": "modules/succ/assets/icons/5-torch.svg",
    "invisible": "modules/succ/assets/icons/m-invisible.svg",
    "smite": "modules/succ/assets/icons/m-smite.svg",
    "protection": "modules/succ/assets/icons/m-protection.svg"
}
```
You'll have to enter the proper file paths (relative to your data flder) to your icons where the default paths are right now. Then enter the whole code into the SUCC setting "icon definitions". Save and reload your world.

## Deep changes
TBD.